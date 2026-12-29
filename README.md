### [haskell-updates build report from hydra](https://hydra.nixos.org/jobset/nixpkgs/haskell-updates)
*evaluation [1833522](https://hydra.nixos.org/eval/1833522) of nixpkgs commit [b7316b5](https://github.com/NixOS/nixpkgs/commits/b7316b5655766c753963f72c86c77effcc56c7e4) as of 2026-12-29 14:45 UTC*

🟡 **Potential issues** (and possibly [evaluation errors](https://hydra.nixos.org/jobset/nixpkgs/haskell-updates))
  * `maintained` jobset failed.

#### Build summary

 | Platform | Failed ❌ | DependencyFailed ❗ | TimedOut ⌛🚫 | Canceled 🚫 | HydraFailure 🚧 | Success ✅ | 
 | --- | --- | --- | --- | --- | --- | --- | 
 | [x86_64-linux 🐧](https://hydra.nixos.org/eval/1833522?filter=.x86_64-linux) | 230 | 221 | 1 | 1 | 1 | 7695 | 
#### Maintained Linux packages with build failure
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805082) [agdaPackages._1lab](https://hydra.nixos.org/eval/1833522?filter=agdaPackages._1lab) @ncfavier
- [ ] [agda2hs](https://hydra.nixos.org/eval/1833522?filter=agda2hs) @ncfavier
  - [[🐧❗]](https://hydra.nixos.org/build/358805239) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.agda2hs)
  - [[🐧❌]](https://hydra.nixos.org/build/358806176) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.agda2hs)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805085) [agdaPackages.agda2hs-base](https://hydra.nixos.org/eval/1833522?filter=agdaPackages.agda2hs-base) @wrvsrx
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805089) [agdaPackages.agdarsec](https://hydra.nixos.org/eval/1833522?filter=agdaPackages.agdarsec) @turion
- [ ] [aws-spend-summary](https://hydra.nixos.org/eval/1833522?filter=aws-spend-summary) @danielrolls
  - [[🐧❌]](https://hydra.nixos.org/build/358805105) [toplevel](https://hydra.nixos.org/eval/1833522?filter=aws-spend-summary)
  - [[🐧❌]](https://hydra.nixos.org/build/358805297) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.aws-spend-summary)
  - [[🐧❌]](https://hydra.nixos.org/build/358806740) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aws-spend-summary)
- [ ] [clay](https://hydra.nixos.org/eval/1833522?filter=clay) @turion
  - [[🐧❌]](https://hydra.nixos.org/build/358805257) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.clay)
  - [[🐧✅]](https://hydra.nixos.org/build/358807239) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.clay)
- [ ] [cornelis](https://hydra.nixos.org/eval/1833522?filter=cornelis) @malob @phijor
  - [[🐧✅]](https://hydra.nixos.org/build/358805099) [toplevel](https://hydra.nixos.org/eval/1833522?filter=cornelis)
  - [[🐧❌]](https://hydra.nixos.org/build/358805295) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.cornelis)
  - [[🐧✅]](https://hydra.nixos.org/build/358807472) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cornelis)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805081) [agdaPackages.cubical](https://hydra.nixos.org/eval/1833522?filter=agdaPackages.cubical) @alexarice @ncfavier @phijor @ryanorendorff
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805143) [agdaPackages.cubical-mini](https://hydra.nixos.org/eval/1833522?filter=agdaPackages.cubical-mini) @thelissimus
- [ ] [duckdb-ffi](https://hydra.nixos.org/eval/1833522?filter=duckdb-ffi) @Ai-Ya-Ya
  - [[🐧❌]](https://hydra.nixos.org/build/358805290) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.duckdb-ffi)
  - [[🐧❌]](https://hydra.nixos.org/build/358807915) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.duckdb-ffi)
- [ ] [essence-of-live-coding](https://hydra.nixos.org/eval/1833522?filter=essence-of-live-coding) @turion
  - [[🐧❌]](https://hydra.nixos.org/build/358805310) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.essence-of-live-coding)
  - [[🐧✅]](https://hydra.nixos.org/build/358808064) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.essence-of-live-coding)
- [ ] [flat](https://hydra.nixos.org/eval/1833522?filter=flat) @sternenseemann
  - [[🐧❌]](https://hydra.nixos.org/build/358805356) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.flat)
  - [[🐧❌]](https://hydra.nixos.org/build/358808232) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.flat)
- [ ] [fused-effects](https://hydra.nixos.org/eval/1833522?filter=fused-effects) @mangoiv
  - [[🐧❌]](https://hydra.nixos.org/build/358805322) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.fused-effects)
  - [[🐧✅]](https://hydra.nixos.org/build/358808353) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fused-effects)
- [ ] [futhark](https://hydra.nixos.org/eval/1833522?filter=futhark) @athas
  - [[🐧❌]](https://hydra.nixos.org/build/358805121) [toplevel](https://hydra.nixos.org/eval/1833522?filter=futhark)
  - [[🐧❗]](https://hydra.nixos.org/build/358805379) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.futhark)
  - [[🐧❌]](https://hydra.nixos.org/build/358808368) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.futhark)
- [ ] [generic-optics](https://hydra.nixos.org/eval/1833522?filter=generic-optics) @maralorn
  - [[🐧❌]](https://hydra.nixos.org/build/358805336) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.generic-optics)
  - [[🐧✅]](https://hydra.nixos.org/build/358808423) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.generic-optics)
- [ ] [ghc-debug-brick](https://hydra.nixos.org/eval/1833522?filter=ghc-debug-brick) @alexfmpe @maralorn
  - [[🐧❌]](https://hydra.nixos.org/build/358805371) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ghc-debug-brick)
  - [[🐧✅]](https://hydra.nixos.org/build/358808536) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ghc-debug-brick)
- [ ] [ghcjs-dom](https://hydra.nixos.org/eval/1833522?filter=ghcjs-dom) @alexfmpe
  - [[🐧❌]](https://hydra.nixos.org/build/358805343) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ghcjs-dom)
  - [[🐧✅]](https://hydra.nixos.org/build/358808581) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ghcjs-dom)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805366) [haskell.packages.ghc9142.haskell-debugger](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.haskell-debugger) @alexfmpe
- [ ] [hercules-ci-optparse-applicative](https://hydra.nixos.org/eval/1833522?filter=hercules-ci-optparse-applicative) @roberth
  - [[🐧❌]](https://hydra.nixos.org/build/358805363) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hercules-ci-optparse-applicative)
  - [[🐧❌]](https://hydra.nixos.org/build/358809120) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hercules-ci-optparse-applicative)
- [ ] [hlint](https://hydra.nixos.org/eval/1833522?filter=hlint) @maralorn
  - [[🐧✅]](https://hydra.nixos.org/build/358813688) [toplevel](https://hydra.nixos.org/eval/1833522?filter=hlint)
  - [[🐧✅]](https://hydra.nixos.org/build/358805172) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.hlint)
  - [[🐧✅]](https://hydra.nixos.org/build/358805195) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9125.hlint)
  - [[🐧❌]](https://hydra.nixos.org/build/358805367) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hlint)
  - [[🐧✅]](https://hydra.nixos.org/build/358805655) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.hlint)
  - [[🐧✅]](https://hydra.nixos.org/build/358805771) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.hlint)
  - [[🐧✅]](https://hydra.nixos.org/build/358805820) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc984.hlint)
  - [[🐧✅]](https://hydra.nixos.org/build/358809214) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hlint)
- [ ] [hnix-store-core_0_9_0_0](https://hydra.nixos.org/eval/1833522?filter=hnix-store-core_0_9_0_0) @sorki
  - [[🐧❌]](https://hydra.nixos.org/build/358805370) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hnix-store-core_0_9_0_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358809236) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix-store-core_0_9_0_0)
- [ ] [hooky](https://hydra.nixos.org/eval/1833522?filter=hooky) @brandonchinn178
  - [[🐧✅]](https://hydra.nixos.org/build/358813698) [toplevel](https://hydra.nixos.org/eval/1833522?filter=hooky)
  - [[🐧❗]](https://hydra.nixos.org/build/358805374) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hooky)
  - [[🐧❌]](https://hydra.nixos.org/build/358809306) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hooky)
- [ ] [ihp-hsx](https://hydra.nixos.org/eval/1833522?filter=ihp-hsx) @mpscholten
  - [[🐧❌]](https://hydra.nixos.org/build/358805397) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ihp-hsx)
  - [[🐧✅]](https://hydra.nixos.org/build/358809647) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ihp-hsx)
- [ ] [ihp-migrate](https://hydra.nixos.org/eval/1833522?filter=ihp-migrate) @mpscholten
  - [[🐧❗]](https://hydra.nixos.org/build/358805430) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ihp-migrate)
  - [[🐧❌]](https://hydra.nixos.org/build/358809599) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ihp-migrate)
- [ ] [ihp-openai](https://hydra.nixos.org/eval/1833522?filter=ihp-openai) @mpscholten
  - [[🐧❌]](https://hydra.nixos.org/build/358805407) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ihp-openai)
  - [[🐧✅]](https://hydra.nixos.org/build/358809630) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ihp-openai)
- [ ] [liquidhaskell-boot](https://hydra.nixos.org/eval/1833522?filter=liquidhaskell-boot) @ulysses4ever
  - [[🐧❗]](https://hydra.nixos.org/build/358805475) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.liquidhaskell-boot)
  - [[🐧❌]](https://hydra.nixos.org/build/358810204) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.liquidhaskell-boot)
- [ ] [matrix-client](https://hydra.nixos.org/eval/1833522?filter=matrix-client) @maralorn
  - [[🐧❌]](https://hydra.nixos.org/build/358805440) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.matrix-client)
  - [[🐧✅]](https://hydra.nixos.org/build/358810208) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.matrix-client)
- [ ] [monad-bayes](https://hydra.nixos.org/eval/1833522?filter=monad-bayes) @turion
  - [[🐧❌]](https://hydra.nixos.org/build/358805481) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.monad-bayes)
  - [[🐧❌]](https://hydra.nixos.org/build/358810355) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.monad-bayes)
- [ ] [nix-diff](https://hydra.nixos.org/eval/1833522?filter=nix-diff) @sorki @terlar
  - [[🐧✅]](https://hydra.nixos.org/build/358813694) [toplevel](https://hydra.nixos.org/eval/1833522?filter=nix-diff)
  - [[🐧❌]](https://hydra.nixos.org/build/358805490) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.nix-diff)
  - [[🐧✅]](https://hydra.nixos.org/build/358810690) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.nix-diff)
- [ ] [nix-serve-ng](https://hydra.nixos.org/eval/1833522?filter=nix-serve-ng) @sternenseemann
  - [[🐧❌]](https://hydra.nixos.org/build/358805508) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.nix-serve-ng)
  - [[🐧❌]](https://hydra.nixos.org/build/358810713) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.nix-serve-ng)
- [ ] [optics](https://hydra.nixos.org/eval/1833522?filter=optics) @maralorn
  - [[🐧❌]](https://hydra.nixos.org/build/358805486) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.optics)
  - [[🐧✅]](https://hydra.nixos.org/build/358810779) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.optics)
- [ ] [postgresql-simple](https://hydra.nixos.org/eval/1833522?filter=postgresql-simple) @maralorn
  - [[🐧❌]](https://hydra.nixos.org/build/358805502) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.postgresql-simple)
  - [[🐧✅]](https://hydra.nixos.org/build/358811142) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.postgresql-simple)
- [ ] [proto3-wire](https://hydra.nixos.org/eval/1833522?filter=proto3-wire) @alexfmpe
  - [[🐧❌]](https://hydra.nixos.org/build/358805515) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.proto3-wire)
  - [[🐧✅]](https://hydra.nixos.org/build/358811282) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.proto3-wire)
- [ ] [sel](https://hydra.nixos.org/eval/1833522?filter=sel) @mangoiv
  - [[🐧❌]](https://hydra.nixos.org/build/358805555) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.sel)
  - [[🐧❌]](https://hydra.nixos.org/build/358811756) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.sel)
- [ ] [shellify](https://hydra.nixos.org/eval/1833522?filter=shellify) @danielrolls
  - [[🐧❌]](https://hydra.nixos.org/build/358805529) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.shellify)
  - [[🐧✅]](https://hydra.nixos.org/build/358811916) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.shellify)
- [ ] [soxlib](https://hydra.nixos.org/eval/1833522?filter=soxlib) @thielema
  - [[🐧❌]](https://hydra.nixos.org/build/358805542) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.soxlib)
  - [[🐧❌]](https://hydra.nixos.org/build/358812084) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.soxlib)
- [ ] [specup](https://hydra.nixos.org/eval/1833522?filter=specup) @danielrolls
  - [[🐧✅]](https://hydra.nixos.org/build/358813784) [toplevel](https://hydra.nixos.org/eval/1833522?filter=specup)
  - [[🐧❌]](https://hydra.nixos.org/build/358805545) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.specup)
  - [[🐧✅]](https://hydra.nixos.org/build/358812166) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.specup)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805094) [agdaPackages.standard-library-meta](https://hydra.nixos.org/eval/1833522?filter=agdaPackages.standard-library-meta) @carlostome
- [ ] [synthesizer-core](https://hydra.nixos.org/eval/1833522?filter=synthesizer-core) @thielema
  - [[🐧❌]](https://hydra.nixos.org/build/358805565) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.synthesizer-core)
  - [[🐧❌]](https://hydra.nixos.org/build/358812629) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.synthesizer-core)
- [ ] [taskwarrior](https://hydra.nixos.org/eval/1833522?filter=taskwarrior) @maralorn
  - [[🐧❌]](https://hydra.nixos.org/build/358805577) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.taskwarrior)
  - [[🐧❌]](https://hydra.nixos.org/build/358812715) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.taskwarrior)
- [ ] [warp-systemd](https://hydra.nixos.org/eval/1833522?filter=warp-systemd) @mpscholten
  - [[🐧❌]](https://hydra.nixos.org/build/358805602) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.warp-systemd)
  - [[🐧✅]](https://hydra.nixos.org/build/358813374) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.warp-systemd)
- [ ] [yaya-containers](https://hydra.nixos.org/eval/1833522?filter=yaya-containers) @sellout
  - [[🐧❌]](https://hydra.nixos.org/build/358805635) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.yaya-containers)
  - [[🐧✅]](https://hydra.nixos.org/build/358813651) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.yaya-containers)
- [ ] [zre](https://hydra.nixos.org/eval/1833522?filter=zre) @sorki
  - [[🐧❌]](https://hydra.nixos.org/build/358805614) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.zre)
  - [[🐧❌]](https://hydra.nixos.org/build/358813681) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.zre)
#### Maintained Linux packages with failed dependency
- [ ] [Agda](https://hydra.nixos.org/eval/1833522?filter=Agda) @iblech @ncfavier @turion
  - [[🐧❗]](https://hydra.nixos.org/build/358805230) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.Agda)
  - [[🐧✅]](https://hydra.nixos.org/build/358805726) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.Agda)
- [ ] [align-audio](https://hydra.nixos.org/eval/1833522?filter=align-audio) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805228) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.align-audio)
  - [[🐧❗]](https://hydra.nixos.org/build/358806281) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.align-audio)
- [ ] [audacity](https://hydra.nixos.org/eval/1833522?filter=audacity) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805219) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.audacity)
  - [[🐧❗]](https://hydra.nixos.org/build/358806726) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.audacity)
- [ ] [beam-duckdb](https://hydra.nixos.org/eval/1833522?filter=beam-duckdb) @Ai-Ya-Ya
  - [[🐧❗]](https://hydra.nixos.org/build/358805251) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.beam-duckdb)
  - [[🐧❗]](https://hydra.nixos.org/build/358806851) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.beam-duckdb)
- [ ] [blockfrost-client](https://hydra.nixos.org/eval/1833522?filter=blockfrost-client) @sorki
  - [[🐧❗]](https://hydra.nixos.org/build/358805341) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.blockfrost-client)
  - [[🐧✅]](https://hydra.nixos.org/build/358806987) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.blockfrost-client)
- [ ] [cabal-install_3_14_2_0](https://hydra.nixos.org/eval/1833522?filter=cabal-install_3_14_2_0) @sternenseemann
  - [[🐧❗]](https://hydra.nixos.org/build/358805252) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.cabal-install_3_14_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358807127) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cabal-install_3_14_2_0)
- [ ] [cachix](https://hydra.nixos.org/eval/1833522?filter=cachix) @domenkozar
  - [[🐧✅]](https://hydra.nixos.org/build/358805153) [toplevel](https://hydra.nixos.org/eval/1833522?filter=cachix)
  - [[🐧❗]](https://hydra.nixos.org/build/358805387) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.cachix)
  - [[🐧✅]](https://hydra.nixos.org/build/358807129) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cachix)
- [ ] [diagrams](https://hydra.nixos.org/eval/1833522?filter=diagrams) @sternenseemann
  - [[🐧❗]](https://hydra.nixos.org/build/358805353) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.diagrams)
  - [[🐧✅]](https://hydra.nixos.org/build/358807778) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.diagrams)
- [ ] [duckdb-simple](https://hydra.nixos.org/eval/1833522?filter=duckdb-simple) @Ai-Ya-Ya
  - [[🐧❗]](https://hydra.nixos.org/build/358805291) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.duckdb-simple)
  - [[🐧❗]](https://hydra.nixos.org/build/358807918) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.duckdb-simple)
- [ ] [duckling](https://hydra.nixos.org/eval/1833522?filter=duckling) @charludo
  - [[🐧❗]](https://hydra.nixos.org/build/358805328) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.duckling)
  - [[🐧✅]](https://hydra.nixos.org/build/358807941) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.duckling)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358956078) [echidna](https://hydra.nixos.org/eval/1833522?filter=echidna) @arcz @hellwolf
- [ ] [essence-of-live-coding-gloss](https://hydra.nixos.org/eval/1833522?filter=essence-of-live-coding-gloss) @turion
  - [[🐧❗]](https://hydra.nixos.org/build/358805355) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.essence-of-live-coding-gloss)
  - [[🐧✅]](https://hydra.nixos.org/build/358808072) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.essence-of-live-coding-gloss)
- [ ] [essence-of-live-coding-pulse](https://hydra.nixos.org/eval/1833522?filter=essence-of-live-coding-pulse) @turion
  - [[🐧❗]](https://hydra.nixos.org/build/358805329) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.essence-of-live-coding-pulse)
  - [[🐧✅]](https://hydra.nixos.org/build/358808082) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.essence-of-live-coding-pulse)
- [ ] [essence-of-live-coding-quickcheck](https://hydra.nixos.org/eval/1833522?filter=essence-of-live-coding-quickcheck) @turion
  - [[🐧❗]](https://hydra.nixos.org/build/358805318) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.essence-of-live-coding-quickcheck)
  - [[🐧✅]](https://hydra.nixos.org/build/358808077) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.essence-of-live-coding-quickcheck)
- [ ] [essence-of-live-coding-warp](https://hydra.nixos.org/eval/1833522?filter=essence-of-live-coding-warp) @turion
  - [[🐧❗]](https://hydra.nixos.org/build/358805320) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.essence-of-live-coding-warp)
  - [[🐧✅]](https://hydra.nixos.org/build/358808069) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.essence-of-live-coding-warp)
- [ ] [eventlog2html](https://hydra.nixos.org/eval/1833522?filter=eventlog2html) @alexfmpe @maralorn
  - [[🐧❗]](https://hydra.nixos.org/build/358805325) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.eventlog2html)
  - [[🐧✅]](https://hydra.nixos.org/build/358808204) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.eventlog2html)
- [ ] [gcodehs](https://hydra.nixos.org/eval/1833522?filter=gcodehs) @sorki
  - [[🐧❗]](https://hydra.nixos.org/build/358805345) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.gcodehs)
  - [[🐧✅]](https://hydra.nixos.org/build/358808410) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gcodehs)
- [ ] [ghc910](https://hydra.nixos.org/eval/1833522?filter=ghc910) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805108) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc910)
  - [[🐧✅]](https://hydra.nixos.org/build/358805129) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc910)
  - [[🐧🚫]](https://hydra.nixos.org/build/358813749) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc910)
  - [[🐧❗]](https://hydra.nixos.org/build/358813747) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc910)
- [ ] [ghc9103](https://hydra.nixos.org/eval/1833522?filter=ghc9103) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805109) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc9103)
  - [[🐧✅]](https://hydra.nixos.org/build/358805128) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc9103)
  - [[🐧❗]](https://hydra.nixos.org/build/358813748) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc9103)
  - [[🐧❗]](https://hydra.nixos.org/build/358813746) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc9103)
- [ ] [ghc912](https://hydra.nixos.org/eval/1833522?filter=ghc912) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805110) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc912)
  - [[🐧✅]](https://hydra.nixos.org/build/358805130) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc912)
  - [[🐧❗]](https://hydra.nixos.org/build/358813769) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc912)
  - [[🐧❗]](https://hydra.nixos.org/build/358813766) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc912)
- [ ] [ghc9125](https://hydra.nixos.org/eval/1833522?filter=ghc9125) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805111) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc9125)
  - [[🐧✅]](https://hydra.nixos.org/build/358805131) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc9125)
  - [[🐧❗]](https://hydra.nixos.org/build/358813770) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc9125)
  - [[🐧❗]](https://hydra.nixos.org/build/358813765) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc9125)
- [ ] [ghc914](https://hydra.nixos.org/eval/1833522?filter=ghc914) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805124) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc914)
  - [[🐧✅]](https://hydra.nixos.org/build/358805132) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc914)
  - [[🐧❗]](https://hydra.nixos.org/build/358813782) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc914)
  - [[🐧❗]](https://hydra.nixos.org/build/358813793) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc914)
- [ ] [ghc9142](https://hydra.nixos.org/eval/1833522?filter=ghc9142) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805127) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc9142)
  - [[🐧✅]](https://hydra.nixos.org/build/358805133) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc9142)
  - [[🐧❗]](https://hydra.nixos.org/build/358813783) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc9142)
  - [[🐧❗]](https://hydra.nixos.org/build/358813794) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc9142)
- [ ] [ghc94](https://hydra.nixos.org/eval/1833522?filter=ghc94) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805114) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc94)
  - [[🐧✅]](https://hydra.nixos.org/build/358805135) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc94)
  - [[🐧❗]](https://hydra.nixos.org/build/358813739) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc94)
  - [[🐧❗]](https://hydra.nixos.org/build/358813750) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc94)
- [ ] [ghc948](https://hydra.nixos.org/eval/1833522?filter=ghc948) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805115) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc948)
  - [[🐧✅]](https://hydra.nixos.org/build/358805136) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc948)
  - [[🐧✅]](https://hydra.nixos.org/build/358813715) [pkgsCross.aarch64-multiplatform.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.aarch64-multiplatform.haskell.compiler.ghc948)
  - [[🐧✅]](https://hydra.nixos.org/build/358813735) [pkgsCross.riscv64.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.riscv64.haskell.compiler.ghc948)
  - [[🐧❗]](https://hydra.nixos.org/build/358813740) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc948)
  - [[🐧❗]](https://hydra.nixos.org/build/358813751) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc948)
- [ ] [ghc96](https://hydra.nixos.org/eval/1833522?filter=ghc96) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805162) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc96)
  - [[🐧✅]](https://hydra.nixos.org/build/358805159) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc96)
  - [[🐧❗]](https://hydra.nixos.org/build/358813754) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc96)
  - [[🐧❗]](https://hydra.nixos.org/build/358813756) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc96)
- [ ] [ghc967](https://hydra.nixos.org/eval/1833522?filter=ghc967) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805161) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc967)
  - [[🐧✅]](https://hydra.nixos.org/build/358805160) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc967)
  - [[🐧❗]](https://hydra.nixos.org/build/358813753) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc967)
  - [[🐧❗]](https://hydra.nixos.org/build/358813755) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc967)
- [ ] [ghc98](https://hydra.nixos.org/eval/1833522?filter=ghc98) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805118) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc98)
  - [[🐧✅]](https://hydra.nixos.org/build/358805138) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc98)
  - [[🐧❗]](https://hydra.nixos.org/build/358813745) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc98)
  - [[🐧❗]](https://hydra.nixos.org/build/358813758) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc98)
- [ ] [ghc984](https://hydra.nixos.org/eval/1833522?filter=ghc984) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805119) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghc984)
  - [[🐧✅]](https://hydra.nixos.org/build/358805137) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghc984)
  - [[🐧❗]](https://hydra.nixos.org/build/358813744) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghc984)
  - [[🐧❗]](https://hydra.nixos.org/build/358813757) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghc984)
- [ ] [ghcHEAD](https://hydra.nixos.org/eval/1833522?filter=ghcHEAD) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805134) [haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.ghcHEAD)
  - [[🐧✅]](https://hydra.nixos.org/build/358805139) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=haskell.compiler.native-bignum.ghcHEAD)
  - [[🐧❗]](https://hydra.nixos.org/build/358813763) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.ghcHEAD)
  - [[🐧❗]](https://hydra.nixos.org/build/358813768) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskell.compiler.native-bignum.ghcHEAD)
- [ ] [gitit](https://hydra.nixos.org/eval/1833522?filter=gitit) @sternenseemann
  - [[🐧❗]](https://hydra.nixos.org/build/358805151) [toplevel](https://hydra.nixos.org/eval/1833522?filter=gitit)
  - [[🐧❗]](https://hydra.nixos.org/build/358805389) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.gitit)
  - [[🐧❗]](https://hydra.nixos.org/build/358808644) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gitit)
- [ ] [hello](https://hydra.nixos.org/eval/1833522?filter=hello) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358809100) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813721) [pkgsCross.aarch64-multiplatform.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.aarch64-multiplatform.haskellPackages.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813726) [pkgsCross.ghcjs.haskell.packages.ghc912](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskell.packages.ghc912.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813728) [pkgsCross.ghcjs.haskell.packages.ghcHEAD](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskell.packages.ghcHEAD.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813738) [pkgsCross.ghcjs.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskellPackages.hello)
  - [[🐧❗]](https://hydra.nixos.org/build/358813771) [pkgsMusl.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskellPackages.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813762) [pkgsStatic.haskell.packages.native-bignum.ghc948](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskell.packages.native-bignum.ghc948.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813819) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskellPackages.hello)
  - [[🐧✅]](https://hydra.nixos.org/build/358813822) [tests.haskell.ghcWithPackages](https://hydra.nixos.org/eval/1833522?filter=tests.haskell.ghcWithPackages.hello)
- [ ] [himari](https://hydra.nixos.org/eval/1833522?filter=himari) @ncaq
  - [[🐧❗]](https://hydra.nixos.org/build/358805369) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.himari)
  - [[🐧✅]](https://hydra.nixos.org/build/358809198) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.himari)
- [ ] [hledger-web](https://hydra.nixos.org/eval/1833522?filter=hledger-web) @maralorn
  - [[🐧✅]](https://hydra.nixos.org/build/358813684) [toplevel](https://hydra.nixos.org/eval/1833522?filter=hledger-web)
  - [[🐧❗]](https://hydra.nixos.org/build/358805540) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hledger-web)
  - [[🐧✅]](https://hydra.nixos.org/build/358809241) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hledger-web)
- [ ] [hmm-lapack](https://hydra.nixos.org/eval/1833522?filter=hmm-lapack) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805380) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hmm-lapack)
  - [[🐧✅]](https://hydra.nixos.org/build/358809285) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hmm-lapack)
- [ ] [hnix](https://hydra.nixos.org/eval/1833522?filter=hnix) @sorki
  - [[🐧❗]](https://hydra.nixos.org/build/358805392) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hnix)
  - [[🐧✅]](https://hydra.nixos.org/build/358809237) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix)
- [ ] [hnix-store-core](https://hydra.nixos.org/eval/1833522?filter=hnix-store-core) @sorki
  - [[🐧❗]](https://hydra.nixos.org/build/358805372) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hnix-store-core)
  - [[🐧✅]](https://hydra.nixos.org/build/358809234) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix-store-core)
- [ ] [hnix-store-remote](https://hydra.nixos.org/eval/1833522?filter=hnix-store-remote) @sorki
  - [[🐧❗]](https://hydra.nixos.org/build/358805378) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hnix-store-remote)
  - [[🐧✅]](https://hydra.nixos.org/build/358809239) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix-store-remote)
- [ ] [html-parse-util](https://hydra.nixos.org/eval/1833522?filter=html-parse-util) @slotThe
  - [[🐧❗]](https://hydra.nixos.org/build/358805400) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.html-parse-util)
  - [[🐧✅]](https://hydra.nixos.org/build/358809456) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.html-parse-util)
- [ ] [ihp-postgresql-simple-extra](https://hydra.nixos.org/eval/1833522?filter=ihp-postgresql-simple-extra) @mpscholten
  - [[🐧❗]](https://hydra.nixos.org/build/358805564) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ihp-postgresql-simple-extra)
  - [[🐧✅]](https://hydra.nixos.org/build/358809605) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ihp-postgresql-simple-extra)
- [ ] [lapack](https://hydra.nixos.org/eval/1833522?filter=lapack) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805409) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.lapack)
  - [[🐧✅]](https://hydra.nixos.org/build/358809910) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lapack)
- [ ] [lapack-hmatrix](https://hydra.nixos.org/eval/1833522?filter=lapack-hmatrix) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805429) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.lapack-hmatrix)
  - [[🐧✅]](https://hydra.nixos.org/build/358809922) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lapack-hmatrix)
- [ ] [linear-circuit](https://hydra.nixos.org/eval/1833522?filter=linear-circuit) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805432) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.linear-circuit)
  - [[🐧✅]](https://hydra.nixos.org/build/358810036) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.linear-circuit)
- [ ] [liquid-fixpoint](https://hydra.nixos.org/eval/1833522?filter=liquid-fixpoint) @ulysses4ever
  - [[🐧❗]](https://hydra.nixos.org/build/358805443) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.liquid-fixpoint)
  - [[🐧✅]](https://hydra.nixos.org/build/358810201) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.liquid-fixpoint)
- [ ] [liquidhaskell](https://hydra.nixos.org/eval/1833522?filter=liquidhaskell) @ulysses4ever
  - [[🐧❗]](https://hydra.nixos.org/build/358805476) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.liquidhaskell)
  - [[🐧❗]](https://hydra.nixos.org/build/358810207) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.liquidhaskell)
- [ ] [magico](https://hydra.nixos.org/eval/1833522?filter=magico) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805439) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.magico)
  - [[🐧✅]](https://hydra.nixos.org/build/358810168) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.magico)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813760) [maintained](https://hydra.nixos.org/eval/1833522?filter=maintained) @cdepillabout @maralorn @sternenseemann @wolfgangwalther
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813759) [maintained-next](https://hydra.nixos.org/eval/1833522?filter=maintained-next) @cdepillabout @maralorn @sternenseemann @wolfgangwalther
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813719) [mergeable-next](https://hydra.nixos.org/eval/1833522?filter=mergeable-next) @cdepillabout @maralorn @sternenseemann @wolfgangwalther
- [ ] [midi-music-box](https://hydra.nixos.org/eval/1833522?filter=midi-music-box) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805450) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.midi-music-box)
  - [[🐧✅]](https://hydra.nixos.org/build/358810348) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.midi-music-box)
- [ ] [minio-hs](https://hydra.nixos.org/eval/1833522?filter=minio-hs) @mpscholten
  - [[🐧❗]](https://hydra.nixos.org/build/358805455) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.minio-hs)
  - [[🐧✅]](https://hydra.nixos.org/build/358810307) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.minio-hs)
- [ ] [mmark-ext](https://hydra.nixos.org/eval/1833522?filter=mmark-ext) @mpscholten
  - [[🐧❗]](https://hydra.nixos.org/build/358805472) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.mmark-ext)
  - [[🐧✅]](https://hydra.nixos.org/build/358810358) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mmark-ext)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813773) [muslGHCs](https://hydra.nixos.org/eval/1833522?filter=muslGHCs) @nh2
- [ ] [nix-tree](https://hydra.nixos.org/eval/1833522?filter=nix-tree) @utdemir
  - [[🐧✅]](https://hydra.nixos.org/build/358813706) [toplevel](https://hydra.nixos.org/eval/1833522?filter=nix-tree)
  - [[🐧❗]](https://hydra.nixos.org/build/358805483) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.nix-tree)
  - [[🐧✅]](https://hydra.nixos.org/build/358810630) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.nix-tree)
- [ ] [postgrest](https://hydra.nixos.org/eval/1833522?filter=postgrest) @wolfgangwalther
  - [[🐧❗]](https://hydra.nixos.org/build/358805647) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.postgrest)
  - [[🐧✅]](https://hydra.nixos.org/build/358811377) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.postgrest)
  - [[🐧✅]](https://hydra.nixos.org/build/358813828) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskellPackages.postgrest)
- [ ] [proto-lens-arbitrary](https://hydra.nixos.org/eval/1833522?filter=proto-lens-arbitrary) @alexfmpe
  - [[🐧❗]](https://hydra.nixos.org/build/358805503) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.proto-lens-arbitrary)
  - [[🐧✅]](https://hydra.nixos.org/build/358811279) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.proto-lens-arbitrary)
- [ ] [proto3-suite](https://hydra.nixos.org/eval/1833522?filter=proto3-suite) @alexfmpe
  - [[🐧❗]](https://hydra.nixos.org/build/358805538) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.proto3-suite)
  - [[🐧✅]](https://hydra.nixos.org/build/358811285) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.proto3-suite)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813752) [pkgsCross.ghcjs.haskell.packages.ghc912.reflex-dom](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskell.packages.ghc912.reflex-dom) @maralorn
- [ ] [resistor-cube](https://hydra.nixos.org/eval/1833522?filter=resistor-cube) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805548) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.resistor-cube)
  - [[🐧✅]](https://hydra.nixos.org/build/358811626) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.resistor-cube)
- [ ] [sound-collage](https://hydra.nixos.org/eval/1833522?filter=sound-collage) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805580) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.sound-collage)
  - [[🐧❗]](https://hydra.nixos.org/build/358812083) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.sound-collage)
- [ ] [split-record](https://hydra.nixos.org/eval/1833522?filter=split-record) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805547) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.split-record)
  - [[🐧❗]](https://hydra.nixos.org/build/358812137) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.split-record)
- [ ] [synthesizer-alsa](https://hydra.nixos.org/eval/1833522?filter=synthesizer-alsa) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805581) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.synthesizer-alsa)
  - [[🐧❗]](https://hydra.nixos.org/build/358812685) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.synthesizer-alsa)
- [ ] [synthesizer-dimensional](https://hydra.nixos.org/eval/1833522?filter=synthesizer-dimensional) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805569) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.synthesizer-dimensional)
  - [[🐧❗]](https://hydra.nixos.org/build/358812641) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.synthesizer-dimensional)
- [ ] [synthesizer-midi](https://hydra.nixos.org/eval/1833522?filter=synthesizer-midi) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805571) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.synthesizer-midi)
  - [[🐧❗]](https://hydra.nixos.org/build/358812664) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.synthesizer-midi)
- [ ] [threadscope](https://hydra.nixos.org/eval/1833522?filter=threadscope) @alexfmpe @maralorn
  - [[🐧❗]](https://hydra.nixos.org/build/358805640) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.threadscope)
  - [[🐧✅]](https://hydra.nixos.org/build/358812883) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.threadscope)
- [ ] [typerep-map](https://hydra.nixos.org/eval/1833522?filter=typerep-map) @mpscholten
  - [[🐧❗]](https://hydra.nixos.org/build/358805611) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.typerep-map)
  - [[🐧✅]](https://hydra.nixos.org/build/358813082) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.typerep-map)
- [ ] [unclogging](https://hydra.nixos.org/eval/1833522?filter=unclogging) @mangoiv
  - [[🐧❗]](https://hydra.nixos.org/build/358805609) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.unclogging)
  - [[🐧✅]](https://hydra.nixos.org/build/358813187) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.unclogging)
- [ ] [update-nix-fetchgit](https://hydra.nixos.org/eval/1833522?filter=update-nix-fetchgit) @sorki
  - [[🐧✅]](https://hydra.nixos.org/build/358813818) [toplevel](https://hydra.nixos.org/eval/1833522?filter=update-nix-fetchgit)
  - [[🐧❗]](https://hydra.nixos.org/build/358805617) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.update-nix-fetchgit)
  - [[🐧✅]](https://hydra.nixos.org/build/358813219) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.update-nix-fetchgit)
- [ ] [wuerfelschlange](https://hydra.nixos.org/eval/1833522?filter=wuerfelschlange) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805598) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.wuerfelschlange)
  - [[🐧✅]](https://hydra.nixos.org/build/358813495) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wuerfelschlange)
#### Unmaintained packages with build failure
<details><summary>208 job(s) </summary>

- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811088) [haskellPackages.polytropos-plugin](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-plugin)  ⤴️ 22 | 27
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811725) [haskellPackages.scotty](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.scotty)  ⤴️ 11 | 73
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809797) [haskellPackages.jwt](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.jwt)  ⤴️ 6 | 34
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813660) [haskellPackages.zstd-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.zstd-hs)  ⤴️ 5 | 14
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809277) [haskellPackages.hpqtypes](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hpqtypes)  ⤴️ 4 | 6
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812946) [haskellPackages.tmp-proc](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tmp-proc)  ⤴️ 4 | 6
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812507) [haskellPackages.streamly-network-tls](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.streamly-network-tls)  ⤴️ 4 | 4
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809242) [haskellPackages.hoauth2](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hoauth2)  ⤴️ 3 | 19
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811296) [haskellPackages.ptr-peeker](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ptr-peeker)  ⤴️ 3 | 19
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811468) [haskellPackages.records-edsl-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.records-edsl-core)  ⤴️ 3 | 5
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806183) [haskellPackages.aihc-parser](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aihc-parser)  ⤴️ 3 | 3
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809492) [haskellPackages.hstratus-auth](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hstratus-auth)  ⤴️ 3 | 3
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809503) [haskellPackages.http-reverse-proxy](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.http-reverse-proxy)  ⤴️ 2 | 12
- [ ] [miso](https://hydra.nixos.org/eval/1833522?filter=miso)  ⤴️ 2 | 8
  - [[🐧✅]](https://hydra.nixos.org/build/358810379) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.miso)
  - [[🐧❌]](https://hydra.nixos.org/build/358813727) [pkgsCross.ghcjs.haskell.packages.ghc912](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskell.packages.ghc912.miso)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808892) [haskellPackages.greskell-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.greskell-core)  ⤴️ 2 | 7
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811274) [haskellPackages.prodapi-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.prodapi-core)  ⤴️ 2 | 5
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808691) [haskellPackages.glue-common](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.glue-common)  ⤴️ 2 | 3
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813376) [haskellPackages.warpy](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.warpy)  ⤴️ 2 | 3
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808184) [haskellPackages.figment](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.figment)  ⤴️ 2 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809158) [haskellPackages.heni](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.heni)  ⤴️ 2 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810820) [haskellPackages.packstream-bolt](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.packstream-bolt)  ⤴️ 2 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811716) [haskellPackages.salmon-ops](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.salmon-ops)  ⤴️ 2 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812508) [haskellPackages.streamly-network-udp](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.streamly-network-udp)  ⤴️ 2 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811389) [haskellPackages.purescript](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.purescript)  ⤴️ 1 | 8
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805867) [haskellPackages.HaskellNet](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.HaskellNet)  ⤴️ 1 | 6
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810949) [haskellPackages.persist](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.persist)  ⤴️ 1 | 6
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811933) [haskellPackages.shomei-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.shomei-core)  ⤴️ 1 | 6
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805993) [haskellPackages.MIP](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.MIP)  ⤴️ 1 | 5
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808006) [haskellPackages.effectful-wayland](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.effectful-wayland)  ⤴️ 1 | 5
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807201) [haskellPackages.cimple](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cimple)  ⤴️ 1 | 3
- [ ] [stylish-haskell](https://hydra.nixos.org/eval/1833522?filter=stylish-haskell)  ⤴️ 1 | 3
  - [[🐧✅]](https://hydra.nixos.org/build/358813786) [toplevel](https://hydra.nixos.org/eval/1833522?filter=stylish-haskell)
  - [[🐧❌]](https://hydra.nixos.org/build/358805575) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.stylish-haskell)
  - [[🐧✅]](https://hydra.nixos.org/build/358812577) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.stylish-haskell)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810054) [haskellPackages.libpg-query](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.libpg-query)  ⤴️ 1 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810722) [haskellPackages.ollama-haskell](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ollama-haskell)  ⤴️ 1 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811376) [haskellPackages.quickspec](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.quickspec)  ⤴️ 1 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806193) [haskellPackages.aihc-cabal-syntax](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aihc-cabal-syntax)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806592) [haskellPackages.ansiform](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ansiform)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807111) [haskellPackages.cardano-c-clib](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cardano-c-clib)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807244) [haskellPackages.clash-protocols](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.clash-protocols)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807328) [haskellPackages.cli-git](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cli-git)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807974) [haskellPackages.effectful-mcp](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.effectful-mcp)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807980) [haskellPackages.effectful-postgresql](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.effectful-postgresql)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809036) [haskellPackages.haskellish](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.haskellish)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809154) [haskellPackages.hgettext](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hgettext)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809188) [haskellPackages.hinagata-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hinagata-core)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809411) [haskellPackages.hls-test-utils](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hls-test-utils)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809522) [haskellPackages.hurl-workbench-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hurl-workbench-core)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809938) [haskellPackages.lazyppl](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lazyppl)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810280) [haskellPackages.megaparsec-utils](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.megaparsec-utils)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810811) [haskellPackages.om-socket](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.om-socket)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811143) [haskellPackages.poppy](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.poppy)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812677) [haskellPackages.talos](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.talos)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813369) [haskellPackages.wal](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wal)  ⤴️ 1 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810981) [haskellPackages.pg-migrate](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.pg-migrate)  ⤴️ 0 | 23
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805900) [haskellPackages.HasBigDecimal](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.HasBigDecimal)  ⤴️ 0 | 12
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810464) [haskellPackages.msgpack](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.msgpack)  ⤴️ 0 | 9
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811609) [haskellPackages.relay-pagination](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.relay-pagination)  ⤴️ 0 | 7
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811823) [haskellPackages.servant-openapi-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.servant-openapi-hs)  ⤴️ 0 | 6
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810122) [haskellPackages.lrucaching](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lrucaching)  ⤴️ 0 | 4
- [ ] [mueval](https://hydra.nixos.org/eval/1833522?filter=mueval)  ⤴️ 0 | 4
  - [[🐧❗]](https://hydra.nixos.org/build/358813705) [toplevel](https://hydra.nixos.org/eval/1833522?filter=mueval)
  - [[🐧❌]](https://hydra.nixos.org/build/358810528) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mueval)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810717) [haskellPackages.number-show](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.number-show)  ⤴️ 0 | 4
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811030) [haskellPackages.pinch](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.pinch)  ⤴️ 0 | 4
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811568) [haskellPackages.rel8-internal](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.rel8-internal)  ⤴️ 0 | 4
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811521) [haskellPackages.reflex-vty](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.reflex-vty)  ⤴️ 0 | 3
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812561) [haskellPackages.strict-base-types](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.strict-base-types)  ⤴️ 0 | 3
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806800) [haskellPackages.bcp47](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bcp47)  ⤴️ 0 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806928) [haskellPackages.bizzlelude](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bizzlelude)  ⤴️ 0 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811800) [haskellPackages.semilattices](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.semilattices)  ⤴️ 0 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811964) [haskellPackages.simple-sql-parser](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.simple-sql-parser)  ⤴️ 0 | 2
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806979) [haskellPackages.brick-panes](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.brick-panes)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807004) [haskellPackages.butcher](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.butcher)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807291) [haskellPackages.coapplicative](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.coapplicative)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807685) [haskellPackages.dataframe-arrow-bridge](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dataframe-arrow-bridge)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809240) [haskellPackages.hnix-store-tests](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix-store-tests)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810620) [haskellPackages.nano-ui-rgfw-bindings](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.nano-ui-rgfw-bindings)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812047) [haskellPackages.shroom](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.shroom)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812989) [haskellPackages.tramaj-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tramaj-hs)  ⤴️ 0 | 1
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813459) [haskellPackages.word8set](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.word8set)  ⤴️ 0 | 1
- [ ] [Cabal_3_18_2_0](https://hydra.nixos.org/eval/1833522?filter=Cabal_3_18_2_0) 
  - [[🐧❌]](https://hydra.nixos.org/build/358805149) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.Cabal_3_18_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805197) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9125.Cabal_3_18_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805200) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.Cabal_3_18_2_0)
  - [[🐧❌]](https://hydra.nixos.org/build/358805628) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.Cabal_3_18_2_0)
  - [[🐧❌]](https://hydra.nixos.org/build/358805645) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.Cabal_3_18_2_0)
  - [[🐧❌]](https://hydra.nixos.org/build/358805673) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc984.Cabal_3_18_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805752) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.Cabal_3_18_2_0)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806076) [haskellPackages.ac-library-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ac-library-hs) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806225) [haskellPackages.agentic-anthropic](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.agentic-anthropic) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806229) [haskellPackages.agentic-jev](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.agentic-jev) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806248) [haskellPackages.agentic-openai](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.agentic-openai) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806184) [haskellPackages.aihc-tar](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aihc-tar) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806665) [haskellPackages.astro](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.astro) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806864) [haskellPackages.bindings-gts](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bindings-gts) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806860) [haskellPackages.bindings-nettle](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bindings-nettle) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806980) [haskellPackages.bluefin-contrib](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bluefin-contrib) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358806966) [haskellPackages.bluefin-random](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bluefin-random) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807056) [haskellPackages.brillo-examples](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.brillo-examples) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807107) [haskellPackages.cabal-buck2](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cabal-buck2) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807087) [haskellPackages.cache-effectful](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cache-effectful) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358956082) [haskellPackages.cadence](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cadence) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807168) [haskellPackages.canontra](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.canontra) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807147) [haskellPackages.cardano-coin-selection](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cardano-coin-selection) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807175) [haskellPackages.cbor-tool](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cbor-tool) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807221) [haskellPackages.cfv](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cfv) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807219) [haskellPackages.circuit-breaker](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.circuit-breaker) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807333) [haskellPackages.compactmap](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.compactmap) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807424) [haskellPackages.control-claude](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.control-claude) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807515) [haskellPackages.crypton-pubkey-types](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.crypton-pubkey-types) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807539) [haskellPackages.cube-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cube-hs) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807572) [haskellPackages.dag-migrations-postgresql-simple](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dag-migrations-postgresql-simple) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358807850) [haskellPackages.diohsc](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.diohsc) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808066) [haskellPackages.encapsule](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.encapsule) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808108) [haskellPackages.exotic-list-monads](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.exotic-list-monads) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808154) [haskellPackages.fastmemo](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fastmemo) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808231) [haskellPackages.fir](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fir) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808218) [haskellPackages.firebase-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.firebase-hs) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808224) [haskellPackages.fixfold](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fixfold) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808222) [haskellPackages.fixfold-blocks](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fixfold-blocks) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808543) [haskellPackages.fluent-lint](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fluent-lint) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808358) [haskellPackages.futhask](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.futhask) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808376) [haskellPackages.fuzzystrmatch-pg](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.fuzzystrmatch-pg) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808459) [haskellPackages.genvalidity-sydtest-aeson](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.genvalidity-sydtest-aeson) 
- [ ] [ghc-lib](https://hydra.nixos.org/eval/1833522?filter=ghc-lib) 
  - [[🐧✅]](https://hydra.nixos.org/build/358805156) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.ghc-lib)
  - [[🐧❌]](https://hydra.nixos.org/build/358805183) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9125.ghc-lib)
  - [[🐧❌]](https://hydra.nixos.org/build/358805331) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ghc-lib)
  - [[🐧✅]](https://hydra.nixos.org/build/358805629) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.ghc-lib)
  - [[🐧❌]](https://hydra.nixos.org/build/358805649) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.ghc-lib)
  - [[🐧✅]](https://hydra.nixos.org/build/358805685) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc984.ghc-lib)
  - [[🐧❌]](https://hydra.nixos.org/build/358808497) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ghc-lib)
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808524) [haskellPackages.ghc-wasm-bindgen](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ghc-wasm-bindgen) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808607) [haskellPackages.gi-astal-network](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gi-astal-network) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808599) [haskellPackages.gi-secret](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gi-secret) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808652) [haskellPackages.github-actions](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.github-actions) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358808871) [haskellPackages.gothic](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gothic) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809052) [haskellPackages.haskoin-node](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.haskoin-node) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809068) [haskellPackages.hasktorch-CudaHashMap](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hasktorch-CudaHashMap) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809127) [haskellPackages.hasql-effectful](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hasql-effectful) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809072) [haskellPackages.hasql-interpolate](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hasql-interpolate) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809098) [haskellPackages.hasskey](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hasskey) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809231) [haskellPackages.hledger-ukcgt](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hledger-ukcgt) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809283) [haskellPackages.hq-json](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hq-json) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809349) [haskellPackages.hs-opentelemetry-instrumentation-amazonka](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hs-opentelemetry-instrumentation-amazonka) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809358) [haskellPackages.hshell](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hshell) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809406) [haskellPackages.hsignal](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hsignal) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809362) [haskellPackages.hsjuiz](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hsjuiz) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809440) [haskellPackages.hsmt](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hsmt) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809632) [haskellPackages.infector-plugin](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.infector-plugin) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809679) [haskellPackages.insert-ordered-containers-lens](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.insert-ordered-containers-lens) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809712) [haskellPackages.insert-ordered-containers-optics](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.insert-ordered-containers-optics) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809750) [haskellPackages.jev](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.jev) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809772) [haskellPackages.jose-jwt-botan](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.jose-jwt-botan) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809873) [haskellPackages.keynub-licdongle](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.keynub-licdongle) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809856) [haskellPackages.ktx-build](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ktx-build) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809916) [haskellPackages.large-anon](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.large-anon) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809973) [haskellPackages.lens-toml-parser](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lens-toml-parser) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358809996) [haskellPackages.libasterix](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.libasterix) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810063) [haskellPackages.lipstick-brick](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lipstick-brick) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810188) [haskellPackages.mangrove-cli](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mangrove-cli) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810285) [haskellPackages.mariadb-haskell](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mariadb-haskell) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810248) [haskellPackages.mdoc](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mdoc) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810413) [haskellPackages.miso-fluent](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.miso-fluent) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810317) [haskellPackages.mitchell-gravity-set](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mitchell-gravity-set) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810345) [haskellPackages.mockcat](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mockcat) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810409) [haskellPackages.monatone](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.monatone) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810508) [haskellPackages.morphism-chess](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.morphism-chess) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810936) [haskellPackages.pandoc-md-slides](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.pandoc-md-slides) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358810944) [haskellPackages.pathfinding](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.pathfinding) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358956088) [haskellPackages.pine](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.pine) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811237) [haskellPackages.ppad-script](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ppad-script) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811314) [haskellPackages.purekell](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.purekell) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811363) [haskellPackages.quickcheck-helpers](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.quickcheck-helpers) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811637) [haskellPackages.rozbir](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.rozbir) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358805521) [haskell.packages.ghc9142.scrod](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.scrod) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811792) [haskellPackages.senbei](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.senbei) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811865) [haskellPackages.servant-auth-docs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.servant-auth-docs) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811825) [haskellPackages.servant-prometheus](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.servant-prometheus) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811915) [haskellPackages.settei-preflight](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.settei-preflight) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811922) [haskellPackages.shodan](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.shodan) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358811967) [haskellPackages.simdy](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.simdy) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812020) [haskellPackages.skews](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.skews) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812006) [haskellPackages.skylighting-lucid](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.skylighting-lucid) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812008) [haskellPackages.slackblocks](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.slackblocks) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812167) [haskellPackages.squeal-postgresql-qq](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.squeal-postgresql-qq) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812227) [haskellPackages.stable-heap](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.stable-heap) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812937) [haskellPackages.terminal-3d-graphics](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.terminal-3d-graphics) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812808) [haskellPackages.text-builder-lawful-conversions](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.text-builder-lawful-conversions) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812903) [haskellPackages.tilia](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tilia) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812935) [haskellPackages.timeout-snooze](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.timeout-snooze) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358812981) [haskellPackages.trackit](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.trackit) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813254) [haskellPackages.unkai](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.unkai) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813360) [haskellPackages.virustotal](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.virustotal) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813317) [haskellPackages.vmodel](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.vmodel) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813399) [haskellPackages.wai-saml2](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wai-saml2) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813407) [haskellPackages.wai-secure-cookies](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wai-secure-cookies) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813370) [haskellPackages.waiz](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.waiz) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813402) [haskellPackages.wasmedge-hs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wasmedge-hs) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813464) [haskellPackages.webauthn-client](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.webauthn-client) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813476) [haskellPackages.workcell](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.workcell) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813599) [haskellPackages.yesod-middleware-csp](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.yesod-middleware-csp) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813607) [haskellPackages.yesod-session-persist](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.yesod-session-persist) 
- [ ] [[🐧❌]](https://hydra.nixos.org/build/358813633) [haskellPackages.yiyd](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.yiyd) 
</details>

#### Unmaintained packages with failed dependency
<details><summary>187 job(s) </summary>

- [ ] [random](https://hydra.nixos.org/eval/1833522?filter=random)  ⤴️ 3871 | 10367
  - [[🐧✅]](https://hydra.nixos.org/build/358805705) [haskell.packages.microhs](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.microhs.random)
  - [[🐧✅]](https://hydra.nixos.org/build/358811398) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.random)
  - [[🐧❗]](https://hydra.nixos.org/build/358813776) [pkgsMusl.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskellPackages.random)
  - [[🐧✅]](https://hydra.nixos.org/build/358813772) [pkgsStatic.haskell.packages.native-bignum.ghc948](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskell.packages.native-bignum.ghc948.random)
  - [[🐧✅]](https://hydra.nixos.org/build/358813821) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskellPackages.random)
- [ ] [lens](https://hydra.nixos.org/eval/1833522?filter=lens)  ⤴️ 661 | 2398
  - [[🐧✅]](https://hydra.nixos.org/build/358809958) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lens)
  - [[🐧❗]](https://hydra.nixos.org/build/358813827) [pkgsMusl.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsMusl.haskellPackages.lens)
  - [[🐧✅]](https://hydra.nixos.org/build/358813764) [pkgsStatic.haskell.packages.native-bignum.ghc948](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskell.packages.native-bignum.ghc948.lens)
  - [[🐧✅]](https://hydra.nixos.org/build/358813823) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsStatic.haskellPackages.lens)
- [ ] [microlens](https://hydra.nixos.org/eval/1833522?filter=microlens)  ⤴️ 585 | 1217
  - [[🐧✅]](https://hydra.nixos.org/build/358810269) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.microlens)
  - [[🐧✅]](https://hydra.nixos.org/build/358813729) [pkgsCross.ghcjs.haskell.packages.ghc912](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskell.packages.ghc912.microlens)
  - [[🐧✅]](https://hydra.nixos.org/build/358813737) [pkgsCross.ghcjs.haskell.packages.ghcHEAD](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskell.packages.ghcHEAD.microlens)
  - [[🐧✅]](https://hydra.nixos.org/build/358813742) [pkgsCross.ghcjs.haskellPackages](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.ghcjs.haskellPackages.microlens)
  - [[🐧❗]](https://hydra.nixos.org/build/358813741) [pkgsCross.mingw-ucrt-x86_64.haskell.packages.ghc912](https://hydra.nixos.org/eval/1833522?filter=pkgsCross.mingw-ucrt-x86_64.haskell.packages.ghc912.microlens)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813349) [haskellPackages.wai-middleware-static](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wai-middleware-static)  ⤴️ 5 | 21
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807659) [haskellPackages.dataframe-parquet](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dataframe-parquet)  ⤴️ 4 | 13
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811078) [haskellPackages.polytropos-dhall](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-dhall)  ⤴️ 4 | 6
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810940) [haskellPackages.penelope-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.penelope-core)  ⤴️ 3 | 7
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808388) [haskellPackages.gachi-schema](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gachi-schema)  ⤴️ 3 | 5
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808852) [haskellPackages.google-cloud-common](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.google-cloud-common)  ⤴️ 3 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811157) [haskellPackages.postgresql-types-algebra](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.postgresql-types-algebra)  ⤴️ 2 | 17
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809802) [haskellPackages.kansas-comet](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.kansas-comet)  ⤴️ 2 | 7
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807670) [haskellPackages.dataframe-lazy](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dataframe-lazy)  ⤴️ 2 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808389) [haskellPackages.gachi-scaffold](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gachi-scaffold)  ⤴️ 2 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813398) [haskellPackages.web-rep](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.web-rep)  ⤴️ 2 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806237) [haskellPackages.aihc-resolve](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aihc-resolve)  ⤴️ 2 | 2
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811166) [haskellPackages.postgresql-types](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.postgresql-types)  ⤴️ 1 | 16
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810979) [haskellPackages.penelope-effects](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.penelope-effects)  ⤴️ 1 | 5
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806981) [haskellPackages.blank-canvas](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.blank-canvas)  ⤴️ 1 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807683) [haskellPackages.dataframe-parquet-th](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dataframe-parquet-th)  ⤴️ 1 | 3
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808393) [haskellPackages.gachi-sync](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gachi-sync)  ⤴️ 1 | 3
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811220) [haskellPackages.prettychart](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.prettychart)  ⤴️ 1 | 2
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806238) [haskellPackages.aihc-tc](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aihc-tc)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806949) [haskellPackages.bolty](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bolty)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807526) [haskellPackages.consumers](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.consumers)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808440) [haskellPackages.genvalidity-dirforest](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.genvalidity-dirforest)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808715) [haskellPackages.glue-core](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.glue-core)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809524) [haskellPackages.hstratus-drive](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hstratus-drive)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809536) [haskellPackages.hstratus-notes](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hstratus-notes)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811090) [haskellPackages.polytropos-aeson](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-aeson)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811140) [haskellPackages.polytropos-openapi3](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-openapi3)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811676) [haskellPackages.roon-api](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.roon-api)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811740) [haskellPackages.salmon-ops-recipes](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.salmon-ops-recipes)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812506) [haskellPackages.streamly-http-tls](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.streamly-http-tls)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812519) [haskellPackages.streamly-websockets-tls](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.streamly-websockets-tls)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813377) [haskellPackages.warpy-server](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.warpy-server)  ⤴️ 1 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811184) [haskellPackages.postgresql-simple-postgresql-types](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.postgresql-simple-postgresql-types)  ⤴️ 0 | 14
- [ ] [hoogle](https://hydra.nixos.org/eval/1833522?filter=hoogle)  ⤴️ 0 | 6
  - [[🐧❗]](https://hydra.nixos.org/build/358805249) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.hoogle)
  - [[🐧✅]](https://hydra.nixos.org/build/358805206) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9125.hoogle)
  - [[🐧✅]](https://hydra.nixos.org/build/358805386) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.hoogle)
  - [[🐧❗]](https://hydra.nixos.org/build/358805743) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.hoogle)
  - [[🐧❗]](https://hydra.nixos.org/build/358806205) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.hoogle)
  - [[🐧❗]](https://hydra.nixos.org/build/358806192) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc984.hoogle)
  - [[🐧✅]](https://hydra.nixos.org/build/358809251) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hoogle)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808900) [haskellPackages.greskell](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.greskell)  ⤴️ 0 | 5
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808893) [haskellPackages.greskell-websocket](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.greskell-websocket)  ⤴️ 0 | 5
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358805868) [haskellPackages.HaskellNet-SSL](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.HaskellNet-SSL)  ⤴️ 0 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810941) [haskellPackages.penelope-static](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.penelope-static)  ⤴️ 0 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811156) [haskellPackages.polytropos-profunctors](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-profunctors)  ⤴️ 0 | 4
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808041) [haskellPackages.ema](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ema)  ⤴️ 0 | 3
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811298) [haskellPackages.prodapi-web](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.prodapi-web)  ⤴️ 0 | 3
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811824) [haskellPackages.servant-health](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.servant-health)  ⤴️ 0 | 3
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807523) [haskellPackages.cql](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cql)  ⤴️ 0 | 2
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807762) [haskellPackages.dataframe](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dataframe)  ⤴️ 0 | 2
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809291) [haskellPackages.hnix-store-aterm](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix-store-aterm)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809253) [haskellPackages.hnix-store-json](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hnix-store-json)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809501) [haskellPackages.hspec-tmp-proc](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hspec-tmp-proc)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809874) [haskellPackages.kubernetes-api-client](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.kubernetes-api-client)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811025) [haskellPackages.perf](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.perf)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811478) [haskellPackages.records-edsl-deriving-aeson](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.records-edsl-deriving-aeson)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811482) [haskellPackages.records-edsl-deriving-openapi3](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.records-edsl-deriving-openapi3)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811484) [haskellPackages.records-edsl-deriving-optics](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.records-edsl-deriving-optics)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811728) [haskellPackages.scotty-tls](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.scotty-tls)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811978) [haskellPackages.shomei-jwt](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.shomei-jwt)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812950) [haskellPackages.tmp-proc-postgres](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tmp-proc-postgres)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813015) [haskellPackages.tmp-proc-redis](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tmp-proc-redis)  ⤴️ 0 | 1
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813341) [haskellPackages.uniform-webserver](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.uniform-webserver)  ⤴️ 0 | 1
- [ ] [Cabal_3_10_3_0](https://hydra.nixos.org/eval/1833522?filter=Cabal_3_10_3_0) 
  - [[🐧✅]](https://hydra.nixos.org/build/358805145) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.Cabal_3_10_3_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805616) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.Cabal_3_10_3_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805641) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.Cabal_3_10_3_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805671) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc984.Cabal_3_10_3_0)
  - [[🐧❗]](https://hydra.nixos.org/build/358805747) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.Cabal_3_10_3_0)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806007) [haskellPackages.MIP-glpk](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.MIP-glpk) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806243) [haskellPackages.aihc](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.aihc) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806284) [haskellPackages.algebra-driven-design](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.algebra-driven-design) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806599) [haskellPackages.ansido](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ansido) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806627) [haskellPackages.apigen](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.apigen) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806916) [haskellPackages.bindings-directfb](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bindings-directfb) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358806952) [haskellPackages.bolty-streamly](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.bolty-streamly) 
- [ ] [cabal2nix-unstable](https://hydra.nixos.org/eval/1833522?filter=cabal2nix-unstable) 
  - [[🐧❗]](https://hydra.nixos.org/build/358805246) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.cabal2nix-unstable)
  - [[🐧✅]](https://hydra.nixos.org/build/358805217) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9125.cabal2nix-unstable)
  - [[🐧✅]](https://hydra.nixos.org/build/358805368) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.cabal2nix-unstable)
  - [[🐧❗]](https://hydra.nixos.org/build/358805695) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.cabal2nix-unstable)
  - [[🐧❗]](https://hydra.nixos.org/build/358805989) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.cabal2nix-unstable)
  - [[🐧❗]](https://hydra.nixos.org/build/358806132) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc984.cabal2nix-unstable)
  - [[🐧✅]](https://hydra.nixos.org/build/358807162) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cabal2nix-unstable)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807257) [haskellPackages.claferwiki](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.claferwiki) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807245) [haskellPackages.clash-vexriscv](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.clash-vexriscv) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807308) [haskellPackages.cometa](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cometa) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807535) [haskellPackages.consumers-metrics-prometheus](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.consumers-metrics-prometheus) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807717) [haskellPackages.cursor-dirforest-gen](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.cursor-dirforest-gen) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807682) [haskellPackages.dataframe-huggingface](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.dataframe-huggingface) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807764) [haskellPackages.devforms](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.devforms) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807783) [haskellPackages.diagrams-canvas](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.diagrams-canvas) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358807997) [haskellPackages.effectful-opaleye](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.effectful-opaleye) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808103) [haskellPackages.effectful-streamly-http-tls](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.effectful-streamly-http-tls) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808086) [haskellPackages.effectful-websockets-tls](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.effectful-websockets-tls) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808228) [haskellPackages.figment-dhall](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.figment-dhall) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808296) [haskellPackages.figment-wai](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.figment-wai) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808219) [haskellPackages.filter-logger](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.filter-logger) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808399) [haskellPackages.gachi-plan](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gachi-plan) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808531) [haskellPackages.genvalidity-mergeless](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.genvalidity-mergeless) 
- [ ] [ghc-tags](https://hydra.nixos.org/eval/1833522?filter=ghc-tags) 
  - [[🐧✅]](https://hydra.nixos.org/build/358805163) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9103.ghc-tags)
  - [[🐧✅]](https://hydra.nixos.org/build/358805185) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9125.ghc-tags)
  - [[🐧✅]](https://hydra.nixos.org/build/358805337) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc9142.ghc-tags)
  - [[🐧✅]](https://hydra.nixos.org/build/358805654) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc948.ghc-tags)
  - [[🐧❗]](https://hydra.nixos.org/build/358805674) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833522?filter=haskell.packages.ghc967.ghc-tags)
  - [[🐧✅]](https://hydra.nixos.org/build/358808512) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.ghc-tags)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808625) [haskellPackages.github-app-token](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.github-app-token) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808734) [haskellPackages.glue-prometheus](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.glue-prometheus) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808658) [haskellPackages.gmail-simple](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.gmail-simple) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808858) [haskellPackages.google-cloud-compute](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.google-cloud-compute) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808861) [haskellPackages.google-cloud-logging](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.google-cloud-logging) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358808854) [haskellPackages.google-cloud-storage](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.google-cloud-storage) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809075) [haskellPackages.haskoin-store](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.haskoin-store) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813700) [hci](https://hydra.nixos.org/eval/1833522?filter=hci) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809194) [haskellPackages.heni-cli](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.heni-cli) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809219) [haskellPackages.heni-hspec](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.heni-hspec) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809207) [haskellPackages.heni-tasty](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.heni-tasty) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809170) [haskellPackages.hercules-ci-cli](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hercules-ci-cli) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809220) [haskellPackages.hinagata-cli](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hinagata-cli) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809191) [haskellPackages.hinagata-postgres](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hinagata-postgres) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809327) [haskellPackages.hpqtypes-effectful](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hpqtypes-effectful) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809279) [haskellPackages.hpqtypes-extras](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hpqtypes-extras) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809342) [haskellPackages.hprox](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hprox) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809586) [haskellPackages.hstratus](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hstratus) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809523) [haskellPackages.hurl-workbench-cli](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.hurl-workbench-cli) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809644) [haskellPackages.infector](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.infector) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809819) [haskellPackages.keera-hails-i18n](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.keera-hails-i18n) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809978) [haskellPackages.keter](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.keter) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809927) [haskellPackages.langchain-hs-ollama](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.langchain-hs-ollama) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358809939) [haskellPackages.lazyppl-singlesite](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.lazyppl-singlesite) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810282) [haskellPackages.megaparsec-time](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.megaparsec-time) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810287) [haskellPackages.mergeless-persistent](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.mergeless-persistent) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810654) [haskellPackages.nix-thunk](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.nix-thunk) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810749) [haskellPackages.oglyad](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.oglyad) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810812) [haskellPackages.om-legion](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.om-legion) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358810983) [haskellPackages.pgstyle](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.pgstyle) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811089) [haskellPackages.polytropos-beam](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-beam) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811075) [haskellPackages.polytropos-cassava](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-cassava) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811076) [haskellPackages.polytropos-cbor](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-cbor) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811085) [haskellPackages.polytropos-docrecords](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-docrecords) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811080) [haskellPackages.polytropos-generics](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-generics) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811100) [haskellPackages.polytropos-hasql](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-hasql) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811126) [haskellPackages.polytropos-lens](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-lens) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811141) [haskellPackages.polytropos-mcp](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-mcp) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811113) [haskellPackages.polytropos-microlens](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-microlens) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811086) [haskellPackages.polytropos-optics](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-optics) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811087) [haskellPackages.polytropos-persistent](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-persistent) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811099) [haskellPackages.polytropos-quickcheck](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-quickcheck) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811091) [haskellPackages.polytropos-reader-soup](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.polytropos-reader-soup) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811149) [haskellPackages.poppy-codegen](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.poppy-codegen) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811384) [haskellPackages.prodapi-pg](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.prodapi-pg) 
- [ ] [purenix](https://hydra.nixos.org/eval/1833522?filter=purenix) 
  - [[🐧❗]](https://hydra.nixos.org/build/358813806) [toplevel](https://hydra.nixos.org/eval/1833522?filter=purenix)
  - [[🐧❗]](https://hydra.nixos.org/build/358811390) [haskellPackages](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.purenix)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811345) [haskellPackages.qhs](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.qhs) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811436) [haskellPackages.raft-consensus-wal](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.raft-consensus-wal) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811537) [haskellPackages.regisseur](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.regisseur) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811697) [haskellPackages.roon-mcp](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.roon-mcp) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811780) [haskellPackages.salmon-apps](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.salmon-apps) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811801) [haskellPackages.scotty-form](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.scotty-form) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358811884) [haskellPackages.shake-futhark](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.shake-futhark) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812050) [haskellPackages.smirk-penelope](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.smirk-penelope) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812603) [haskellPackages.sydtest-mutation](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.sydtest-mutation) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812678) [haskellPackages.talos-aeson](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.talos-aeson) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812896) [haskellPackages.tidal-parse](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tidal-parse) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358812973) [haskellPackages.tmp-proc-rabbitmq](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.tmp-proc-rabbitmq) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813312) [haskellPackages.vega-view](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.vega-view) 
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813351) [haskellPackages.wai-middleware-delegate](https://hydra.nixos.org/eval/1833522?filter=haskellPackages.wai-middleware-delegate) 
</details>

#### Top 50 broken packages, sorted by number of reverse dependencies
<details><summary>50 job(s) </summary>

[haskell98](https://packdeps.haskellers.com/reverse/haskell98) ⤴️ 152  
[gtk](https://packdeps.haskellers.com/reverse/gtk) ⤴️ 117  
[pcre-light](https://packdeps.haskellers.com/reverse/pcre-light) ⤴️ 80  
[enumerator](https://packdeps.haskellers.com/reverse/enumerator) ⤴️ 56  
[derive](https://packdeps.haskellers.com/reverse/derive) ⤴️ 48  
[connection](https://packdeps.haskellers.com/reverse/connection) ⤴️ 45  
[repa](https://packdeps.haskellers.com/reverse/repa) ⤴️ 45  
[fin](https://packdeps.haskellers.com/reverse/fin) ⤴️ 42  
[syb-with-class](https://packdeps.haskellers.com/reverse/syb-with-class) ⤴️ 42  
[MonadCatchIO-transformers](https://packdeps.haskellers.com/reverse/MonadCatchIO-transformers) ⤴️ 41  
[TypeCompose](https://packdeps.haskellers.com/reverse/TypeCompose) ⤴️ 41  
[pqi-ffi](https://packdeps.haskellers.com/reverse/pqi-ffi) ⤴️ 38  
[regex-pcre](https://packdeps.haskellers.com/reverse/regex-pcre) ⤴️ 38  
[esqueleto](https://packdeps.haskellers.com/reverse/esqueleto) ⤴️ 36  
[PrimitiveArray](https://packdeps.haskellers.com/reverse/PrimitiveArray) ⤴️ 35  
[crypto-random](https://packdeps.haskellers.com/reverse/crypto-random) ⤴️ 35  
[postgresql-simple-interval](https://packdeps.haskellers.com/reverse/postgresql-simple-interval) ⤴️ 34  
[validation](https://packdeps.haskellers.com/reverse/validation) ⤴️ 34  
[persistent-postgresql](https://packdeps.haskellers.com/reverse/persistent-postgresql) ⤴️ 33  
[vec](https://packdeps.haskellers.com/reverse/vec) ⤴️ 33  
[yesod-auth](https://packdeps.haskellers.com/reverse/yesod-auth) ⤴️ 33  
[boomerang](https://packdeps.haskellers.com/reverse/boomerang) ⤴️ 32  
[dual](https://packdeps.haskellers.com/reverse/dual) ⤴️ 32  
[hasql-notifications](https://packdeps.haskellers.com/reverse/hasql-notifications) ⤴️ 32  
[hsp](https://packdeps.haskellers.com/reverse/hsp) ⤴️ 32  
[language-ecmascript](https://packdeps.haskellers.com/reverse/language-ecmascript) ⤴️ 31  
[iteratee](https://packdeps.haskellers.com/reverse/iteratee) ⤴️ 29  
[composite-base](https://packdeps.haskellers.com/reverse/composite-base) ⤴️ 28  
[polysemy-resume](https://packdeps.haskellers.com/reverse/polysemy-resume) ⤴️ 28  
[polysemy-conc](https://packdeps.haskellers.com/reverse/polysemy-conc) ⤴️ 27  
[text-format](https://packdeps.haskellers.com/reverse/text-format) ⤴️ 27  
[Yampa](https://packdeps.haskellers.com/reverse/Yampa) ⤴️ 26  
[either-unwrap](https://packdeps.haskellers.com/reverse/either-unwrap) ⤴️ 26  
[openai](https://packdeps.haskellers.com/reverse/openai) ⤴️ 26  
[pcre-heavy](https://packdeps.haskellers.com/reverse/pcre-heavy) ⤴️ 26  
[crypto-numbers](https://packdeps.haskellers.com/reverse/crypto-numbers) ⤴️ 25  
[polysemy-log](https://packdeps.haskellers.com/reverse/polysemy-log) ⤴️ 25  
[HList](https://packdeps.haskellers.com/reverse/HList) ⤴️ 24  
[baikai](https://packdeps.haskellers.com/reverse/baikai) ⤴️ 24  
[digestive-functors](https://packdeps.haskellers.com/reverse/digestive-functors) ⤴️ 24  
[ixset-typed](https://packdeps.haskellers.com/reverse/ixset-typed) ⤴️ 24  
[bits-extra](https://packdeps.haskellers.com/reverse/bits-extra) ⤴️ 23  
[bytestring-trie](https://packdeps.haskellers.com/reverse/bytestring-trie) ⤴️ 23  
[regexpr](https://packdeps.haskellers.com/reverse/regexpr) ⤴️ 23  
[Crypto](https://packdeps.haskellers.com/reverse/Crypto) ⤴️ 22  
[crypto-pubkey](https://packdeps.haskellers.com/reverse/crypto-pubkey) ⤴️ 22  
[haskelldb](https://packdeps.haskellers.com/reverse/haskelldb) ⤴️ 22  
[http2-grpc-types](https://packdeps.haskellers.com/reverse/http2-grpc-types) ⤴️ 22  
[wxdirect](https://packdeps.haskellers.com/reverse/wxdirect) ⤴️ 22  
[BiobaseTypes](https://packdeps.haskellers.com/reverse/BiobaseTypes) ⤴️ 21  
</details>


*⤴️: The number of packages that depend (directly or indirectly) on this package (if any). If two numbers are shown the first (lower) number considers only packages which currently have enabled hydra jobs, i.e. are not marked broken. The second (higher) number considers all packages.*

*Report generated with [maintainers/scripts/haskell/hydra-report.hs](https://github.com/NixOS/nixpkgs/blob/haskell-updates/maintainers/scripts/haskell/hydra-report.hs)*


----------------------------------------------------------------------

This README.md is automatically updated every 6 hours with the status of the
[`haskell-updates` branch/jobset on Hydra](https://hydra.nixos.org/jobset/nixpkgs/haskell-updates)
from [Nixpkgs](https://github.com/NixOS/nixpkgs).  This is mostly only of
interest to the [Nixpkgs Haskell maintainers](https://github.com/orgs/NixOS/teams/haskell).

See the
[haskell-modules/HACKING.md](https://github.com/NixOS/nixpkgs/blob/haskell-updates/pkgs/development/haskell-modules/HACKING.md)
file for more information about this build report.

You may also be interested in the currently open
[`haskell-updates` PR in Nixpkgs](https://github.com/nixos/nixpkgs/pulls?q=is%3Apr+is%3Aopen+head%3Ahaskell-updates).

You can force the GitHub Action to run (and the README.md to be updated) by
manually running the Action.  To do this, go to the Action list screen
(https://github.com/cdepillabout/nix-haskell-updates-status/actions),
click on any of the Workflow runs, and then click the `Re-run jobs` button.
