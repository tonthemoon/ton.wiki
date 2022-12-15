## Nightly release pipeline

```mermaid
sequenceDiagram
  Developer->>GitHub: Push
  Note over Actions: ephemeral build hosts
  Note over Actions: *-nightly actions
  GitHub->>Actions: on.schedule.cron: nightly
  GitHub->>Actions: actions/checkout
  Nixpkgs->>Actions: cachix/install-nix-action
  note over Cachix: [3p]
  Cachix->>Actions: Set up nix binary cache
  Nixpkgs-->>Actions: Fetch deps specified by<br> flake.nix +  flake.lock
  Actions->>Actions: nix build
  Note over GitHub release: release host
  opt linux
    Actions->>GitHub release: gh release create nightly-linux-x86_64
    note over AUR user: [3p] AUR: ton-git-bin<br>(./packages/arch)
    GitHub release->>AUR user: Download nightly-linux-x86_64
  end
  opt deb
    Actions->>Actions: ./packages/deb.sh
    Actions->>GitHub release: gh release create nightly-deb
    note over DEB user: GH release nightly-deb<br>(./packages/deb)
    GitHub release->>DEB user: Download nightly-deb
  end
  opt rpm
    Actions->>Actions: ./packages/rpm.sh
    Note over tonthemoon/ton-repo: release host
    Actions->>tonthemoon/ton-repo: git commit -m "nightly" && git push
    note over RPM user: tonthemoon/ton-repo<br>(./packages/rpm)
    tonthemoon/ton-repo->>RPM user: Download ton-dev.aarch64.rpm
  end
  Actions->>Cachix: Push nix binary cache
  note over Brew user: tap tonthemoon/ton-repo<br>(tonthemoon/homebrew-ton-repo)
  GitHub release->>Brew user: Download nightly-brew-aarch64
  note over Choco user: [3p] choco: ton-nightly<br>(./packages/chocolatey)
  GitHub release->>Choco user: Download nightly-windows-x86_64
```

Legend:
- 3p = third party service for which we need an account