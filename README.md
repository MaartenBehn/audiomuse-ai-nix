# audiomuse-ai-nix

Nix flake and NixOS module for [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI).

## Flake Outputs

- `overlays.cpu` - provides `audiomuse-ai` (CPU) and `audiomuse-ai-models`
- `overlays.nvidia` (also `overlays.default`) - provides `audiomuse-ai` (CUDA/RAPIDS) and `audiomuse-ai-models`
- `packages.x86_64-linux.audiomuse-ai-cpu`
- `packages.x86_64-linux.audiomuse-ai-nvidia` (also `packages.x86_64-linux.default`)
- `packages.x86_64-linux.audiomuse-ai-models`
- `packages.x86_64-linux.navidromePlugins-audiomuse-ai`
- `nixosModules.audiomuse-ai` (also `nixosModules.default`)

## Usage

### Flake input

Add `audiomuse-ai-nix` to your `flake.nix`:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixpkgs-unstable";
    audiomuse.url = "github:MaartenBehn/audiomuse-ai-nix";
    audiomuse.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = { nixpkgs, audiomuse, ... }: {
    nixosConfigurations.server = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        audiomuse.nixosModules.audiomuse-ai
        ./configuration.nix
      ];
    };
  };
}
```

### Basic NixOS configuration (CPU)

Apply `audiomuse.overlays.cpu` (or `audiomuse.overlays.nvidia` for GPU) and enable `services.audiomuse-ai`. When running without an NVIDIA GPU, set `gpu.enable = false`.

```nix
{ pkgs, ... }: {
  nixpkgs.overlays = [ inputs.audiomuse.overlays.cpu ];

  services.audiomuse-ai = {
    enable = true;
    gpu.enable = false;

    host = "127.0.0.1";
    port = 8000;
    musicDir = "/media/music";
    workers.count = 1;
  };
}
```

### Configuration with Jellyfin, sops-nix, plugins, and nginx

If your nixpkgs uses a different channel or you want to scope the overlay to AudioMuse-AI only, you can import `nixpkgs` with the overlay in a `let` binding and pass `package` and `modelsPackage` explicitly.

```nix
{ config, pkgs, inputs, ... }:
let
  audiomuse-pkgs = import inputs.nixpkgs {
    system = pkgs.stdenv.hostPlatform.system;
    overlays = [ inputs.audiomuse.overlays.cpu ];
  };
in {
  sops.templates."audiomuse.env" = {
    content = ''
      JELLYFIN_USER_ID=${config.sops.placeholder."jellyfin_user_id"}
      JELLYFIN_TOKEN=${config.sops.placeholder."jellyfin_audiomuse_key"}
    '';
    owner = "audiomuse";
  };

  # Grant access to the media directory
  users.groups.media.members = [ "audiomuse" ];
  systemd.services.audiomuse-ai.serviceConfig.SupplementaryGroups = [ "media" ];

  services.audiomuse-ai = {
    enable = true;
    gpu.enable = false;

    package = audiomuse-pkgs.audiomuse-ai;
    modelsPackage = audiomuse-pkgs.audiomuse-ai-models;

    host = "127.0.0.1";
    port = 8000;
    musicDir = "/media/music";
    workers.count = 1;

    environmentFile = config.sops.templates."audiomuse.env".path;

    extraEnvironment = {
      MEDIASERVER_TYPE = "jellyfin";
      JELLYFIN_URL = "http://127.0.0.1:8096";
      AUTH_ENABLED = "false";
      FLASK_BUILTIN_HTTPS = "false";
    };

    plugins = {
      enable = true;
      port = 8001;
    };
  };

  services.nginx.virtualHosts."audiomuse.<domain>" = {
    locations."/" = {
      proxyPass = "http://127.0.0.1:8000/";
      proxyWebsockets = true;
    };
  };
}
```

### NVIDIA GPU configuration

For NVIDIA GPU acceleration, use `overlays.nvidia` (with `allowUnfree = true` and `cudaSupport = true`) and leave `gpu.enable = true` (the default):

```nix
{ inputs, ... }: {
  nixpkgs.config = {
    allowUnfree = true;
    cudaSupport = true;
  };
  nixpkgs.overlays = [ inputs.audiomuse.overlays.nvidia ];

  services.audiomuse-ai = {
    enable = true;
    musicDir = "/media/music";
  };
}
```

## Module Options

| Option | Default | Description |
| --- | --- | --- |
| `services.audiomuse-ai.enable` | `false` | Enable AudioMuse-AI API and worker services. |
| `services.audiomuse-ai.package` | `pkgs.audiomuse-ai` | AudioMuse-AI package to use. |
| `services.audiomuse-ai.modelsPackage` | `pkgs.audiomuse-ai-models` | Package containing ONNX models. |
| `services.audiomuse-ai.host` | `"0.0.0.0"` | Host to bind the Flask API server. Opens `port` in the firewall when set to `"0.0.0.0"`. |
| `services.audiomuse-ai.port` | `8000` | Port for the Flask API server. |
| `services.audiomuse-ai.musicDir` | `"/var/lib/musiclibrary"` | Path to the music library. |
| `services.audiomuse-ai.dataDir` | `"/var/lib/audiomuse-ai"` | State, cache, and model directory. |
| `services.audiomuse-ai.user` | `"audiomuse"` | System user for the services. |
| `services.audiomuse-ai.group` | `"audiomuse"` | System group for the services. |
| `services.audiomuse-ai.gpu.enable` | `true` | Enable NVIDIA device access, `video`/`render` groups, and GPU batch settings. |
| `services.audiomuse-ai.gpu.devices` | `["/dev/nvidia0" ...]` | NVIDIA device paths allowed for the service. |
| `services.audiomuse-ai.workers.count` | `2` | Number of default RQ worker services (in addition to `audiomuse-ai-worker-high`). |
| `services.audiomuse-ai.database.*` | `localhost:5432`, db/user `audiomuse` | PostgreSQL connection settings. The module enables PostgreSQL and creates the database/user. |
| `services.audiomuse-ai.environmentFile` | `null` | Path to an environment file for secrets. |
| `services.audiomuse-ai.extraEnvironment` | `{ }` | Additional environment variables passed to the API and workers. |
| `services.audiomuse-ai.plugins.enable` | `false` | Serve packaged plugins via nginx on `127.0.0.1` and add `beets` to `PATH`. |
| `services.audiomuse-ai.plugins.port` | `8001` | Port for the local plugin server. |
| `services.audiomuse-ai.plugins.beets_package` | `pkgs.beets` | Beets package added when `plugins.enable` is true. |

