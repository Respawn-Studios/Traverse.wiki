# Build and contribute

A focused fix, clearer guide or accessibility improvement is welcome. You keep your copyright. Contributions use GPLv3, with no CLA or per-PR legal statement.

## Start from a clean checkout

Follow [Development setup](https://github.com/Respawn-Studios/Traverse/blob/main/docs/engineering/DEVELOPMENT_SETUP.md) for Xcode, Python, the pinned Rust components and public dependency caches. Build outputs and development profiles stay in the checkout's ignored `.build/` directory.

```sh
python3 -B tools/worker_setup.py --install-toolchain --fetch
python3 -B tools/dev.py build
python3 -B tools/dev.py run --skip-build
```

The setup guide also covers building an Intel app from Apple Silicon. Use the compiler and dependencies pinned by the checkout so other contributors can reproduce your build.

## Build from a release's source kit

1. Download the `Traverse-source-…tar.gz` asset from [Releases](https://github.com/Respawn-Studios/Traverse/releases) and unpack it into a new directory. Unpack the two archives inside it named `Traverse-project-source.tar.gz` and `WorkerDependencies.tar.gz`. You should now see a `Traverse-…` project folder and a `CargoCaches` folder.
2. Inside the project, create `.build/ssh-profile-tooling/cargo-home/` and `.build/b10-network-tooling/cargo-home/` if needed. Copy `CargoCaches/sftp/registry` into the first folder and `CargoCaches/smb/registry` into the second.
3. From the project folder, run `python3 -B tools/worker_setup.py --install-toolchain`, followed by `python3 -B tools/dev.py build --unsigned`. The worker registry data comes from the kit. The setup command downloads the pinned compiler if the project doesn't already have it.

## Make one useful change

Find the existing module that owns the behavior, keep filesystem work out of UI callbacks, and reuse the normal operation and presentation paths. Add focused validation for the behavior you changed. A documentation fix doesn't need an entire app regression run.

Pull requests into `main` run ExplorerKit natively on Apple Silicon and Intel, with separate jobs on macOS 15 and newer macOS versions. GitHub compiles both unsigned app variants using the reference Apple Silicon toolchain. Each check reports the OS, architecture and toolchain it used. [Pull request checks](https://github.com/Respawn-Studios/Traverse/actions/workflows/pull-request.yml)

Use the [engineering guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/engineering/README.md) for source ownership and validation, and [Contributing](https://github.com/Respawn-Studios/Traverse/blob/main/CONTRIBUTING.md) for the PR workflow. Add a small user guide update when behavior changes. The [changelog](https://github.com/Respawn-Studios/Traverse/blob/main/CHANGELOG.md) is where people look for what changed.

## Bugs, ideas and security

File reproducible bugs in Issues. Bring questions and ideas to Discussions. Crash-report drafts remain editable, so review paths, server names and screenshots before sharing. [Issues](https://github.com/Respawn-Studios/Traverse/issues) · [Discussions](https://github.com/Respawn-Studios/Traverse/discussions)

Please use [private vulnerability reporting](https://github.com/Respawn-Studios/Traverse/security/advisories/new) for a security issue rather than posting its details in public. [Security](https://github.com/Respawn-Studios/Traverse/blob/main/SECURITY.md) explains the process.
