### [haskell-updates build report from hydra](https://hydra.nixos.org/jobset/nixpkgs/haskell-updates)
*evaluation [1833364](https://hydra.nixos.org/eval/1833364) of nixpkgs commit [39ace22](https://github.com/NixOS/nixpkgs/commits/39ace2284c09af6e6dbf7a6324b05370247d13df) as of 2026-12-25 13:21 UTC*

🔴 **Branch not mergeable**
  * Too many outstanding jobs on x86_64-linux.
  * `mergeable` jobset is not finished.
  * `maintained` jobset is not finished.

#### Build summary

 | Platform | Failed ❌ | DependencyFailed ❗ | Unfinished ⏳ | Success ✅ | 
 | --- | --- | --- | --- | --- | 
 | [x86_64-linux 🐧](https://hydra.nixos.org/eval/1833364?filter=.x86_64-linux) | 1 | 23 | 7330 | 772 | 
#### Maintained Linux packages with failed dependency
- [ ] [diagrams](https://hydra.nixos.org/eval/1833364?filter=diagrams) @sternenseemann
  - [[🐧❗]](https://hydra.nixos.org/build/358805353) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9142.diagrams)
  - [[🐧⏳]](https://hydra.nixos.org/build/358807778) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.diagrams)
- [ ] [essence-of-live-coding-gloss](https://hydra.nixos.org/eval/1833364?filter=essence-of-live-coding-gloss) @turion
  - [[🐧❗]](https://hydra.nixos.org/build/358805355) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9142.essence-of-live-coding-gloss)
  - [[🐧⏳]](https://hydra.nixos.org/build/358808072) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.essence-of-live-coding-gloss)
- [ ] [ghc910](https://hydra.nixos.org/eval/1833364?filter=ghc910) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805108) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc910)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805129) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc910)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813749) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc910)
  - [[🐧❗]](https://hydra.nixos.org/build/358813747) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc910)
- [ ] [ghc9103](https://hydra.nixos.org/eval/1833364?filter=ghc9103) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805109) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc9103)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805128) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc9103)
  - [[🐧❗]](https://hydra.nixos.org/build/358813748) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc9103)
  - [[🐧❗]](https://hydra.nixos.org/build/358813746) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc9103)
- [ ] [ghc912](https://hydra.nixos.org/eval/1833364?filter=ghc912) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805110) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc912)
  - [[🐧✅]](https://hydra.nixos.org/build/358805130) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc912)
  - [[🐧❗]](https://hydra.nixos.org/build/358813769) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc912)
  - [[🐧❗]](https://hydra.nixos.org/build/358813766) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc912)
- [ ] [ghc9125](https://hydra.nixos.org/eval/1833364?filter=ghc9125) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805111) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc9125)
  - [[🐧✅]](https://hydra.nixos.org/build/358805131) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc9125)
  - [[🐧❗]](https://hydra.nixos.org/build/358813770) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc9125)
  - [[🐧❗]](https://hydra.nixos.org/build/358813765) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc9125)
- [ ] [ghc914](https://hydra.nixos.org/eval/1833364?filter=ghc914) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805124) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc914)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805132) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc914)
  - [[🐧❗]](https://hydra.nixos.org/build/358813782) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc914)
  - [[🐧❗]](https://hydra.nixos.org/build/358813793) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc914)
- [ ] [ghc9142](https://hydra.nixos.org/eval/1833364?filter=ghc9142) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805127) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc9142)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805133) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc9142)
  - [[🐧❗]](https://hydra.nixos.org/build/358813783) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc9142)
  - [[🐧❗]](https://hydra.nixos.org/build/358813794) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc9142)
- [ ] [ghc94](https://hydra.nixos.org/eval/1833364?filter=ghc94) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805114) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc94)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805135) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc94)
  - [[🐧❗]](https://hydra.nixos.org/build/358813739) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc94)
  - [[🐧❗]](https://hydra.nixos.org/build/358813750) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc94)
- [ ] [ghc948](https://hydra.nixos.org/eval/1833364?filter=ghc948) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805115) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc948)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805136) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc948)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813715) [pkgsCross.aarch64-multiplatform.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsCross.aarch64-multiplatform.haskell.compiler.ghc948)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813735) [pkgsCross.riscv64.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsCross.riscv64.haskell.compiler.ghc948)
  - [[🐧❗]](https://hydra.nixos.org/build/358813740) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc948)
  - [[🐧❗]](https://hydra.nixos.org/build/358813751) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc948)
- [ ] [ghc96](https://hydra.nixos.org/eval/1833364?filter=ghc96) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805162) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc96)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805159) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc96)
  - [[🐧❗]](https://hydra.nixos.org/build/358813754) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc96)
  - [[🐧❗]](https://hydra.nixos.org/build/358813756) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc96)
- [ ] [ghc967](https://hydra.nixos.org/eval/1833364?filter=ghc967) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805161) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc967)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805160) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc967)
  - [[🐧❗]](https://hydra.nixos.org/build/358813753) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc967)
  - [[🐧❗]](https://hydra.nixos.org/build/358813755) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc967)
- [ ] [ghc98](https://hydra.nixos.org/eval/1833364?filter=ghc98) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805118) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc98)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805138) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc98)
  - [[🐧❗]](https://hydra.nixos.org/build/358813745) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc98)
  - [[🐧❗]](https://hydra.nixos.org/build/358813758) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc98)
- [ ] [ghc984](https://hydra.nixos.org/eval/1833364?filter=ghc984) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧✅]](https://hydra.nixos.org/build/358805119) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghc984)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805137) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghc984)
  - [[🐧❗]](https://hydra.nixos.org/build/358813744) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghc984)
  - [[🐧❗]](https://hydra.nixos.org/build/358813757) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghc984)
- [ ] [ghcHEAD](https://hydra.nixos.org/eval/1833364?filter=ghcHEAD) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧⏳]](https://hydra.nixos.org/build/358805134) [haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.ghcHEAD)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805139) [haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=haskell.compiler.native-bignum.ghcHEAD)
  - [[🐧❗]](https://hydra.nixos.org/build/358813763) [pkgsMusl.haskell.compiler](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.ghcHEAD)
  - [[🐧❗]](https://hydra.nixos.org/build/358813768) [pkgsMusl.haskell.compiler.native-bignum](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskell.compiler.native-bignum.ghcHEAD)
- [ ] [hello](https://hydra.nixos.org/eval/1833364?filter=hello) @cdepillabout @guibou @maralorn @sternenseemann @wolfgangwalther
  - [[🐧⏳]](https://hydra.nixos.org/build/358809100) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813721) [pkgsCross.aarch64-multiplatform.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsCross.aarch64-multiplatform.haskellPackages.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813726) [pkgsCross.ghcjs.haskell.packages.ghc912](https://hydra.nixos.org/eval/1833364?filter=pkgsCross.ghcjs.haskell.packages.ghc912.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813728) [pkgsCross.ghcjs.haskell.packages.ghcHEAD](https://hydra.nixos.org/eval/1833364?filter=pkgsCross.ghcjs.haskell.packages.ghcHEAD.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813738) [pkgsCross.ghcjs.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsCross.ghcjs.haskellPackages.hello)
  - [[🐧❗]](https://hydra.nixos.org/build/358813771) [pkgsMusl.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskellPackages.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813762) [pkgsStatic.haskell.packages.native-bignum.ghc948](https://hydra.nixos.org/eval/1833364?filter=pkgsStatic.haskell.packages.native-bignum.ghc948.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813819) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsStatic.haskellPackages.hello)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813822) [tests.haskell.ghcWithPackages](https://hydra.nixos.org/eval/1833364?filter=tests.haskell.ghcWithPackages.hello)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813759) [maintained-next](https://hydra.nixos.org/eval/1833364?filter=maintained-next) @cdepillabout @maralorn @sternenseemann @wolfgangwalther
- [ ] [midi-music-box](https://hydra.nixos.org/eval/1833364?filter=midi-music-box) @thielema
  - [[🐧❗]](https://hydra.nixos.org/build/358805450) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9142.midi-music-box)
  - [[🐧⏳]](https://hydra.nixos.org/build/358810348) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.midi-music-box)
- [ ] [[🐧❗]](https://hydra.nixos.org/build/358813773) [muslGHCs](https://hydra.nixos.org/eval/1833364?filter=muslGHCs) @nh2
#### Unmaintained packages with build failure
<details><summary>8 job(s) </summary>

- [ ] [Cabal_3_18_2_0](https://hydra.nixos.org/eval/1833364?filter=Cabal_3_18_2_0) 
  - [[🐧❌]](https://hydra.nixos.org/build/358805149) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9103.Cabal_3_18_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805197) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9125.Cabal_3_18_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805200) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9142.Cabal_3_18_2_0)
  - [[🐧❌]](https://hydra.nixos.org/build/358805628) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc948.Cabal_3_18_2_0)
  - [[🐧❌]](https://hydra.nixos.org/build/358805645) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc967.Cabal_3_18_2_0)
  - [[🐧❌]](https://hydra.nixos.org/build/358805673) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc984.Cabal_3_18_2_0)
  - [[🐧✅]](https://hydra.nixos.org/build/358805752) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.Cabal_3_18_2_0)
</details>

#### Unmaintained packages with failed dependency
<details><summary>27 job(s) </summary>

- [ ] [random](https://hydra.nixos.org/eval/1833364?filter=random)  ⤴️ 3871 | 10367
  - [[🐧⏳]](https://hydra.nixos.org/build/358805705) [haskell.packages.microhs](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.microhs.random)
  - [[🐧✅]](https://hydra.nixos.org/build/358811398) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.random)
  - [[🐧❗]](https://hydra.nixos.org/build/358813776) [pkgsMusl.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskellPackages.random)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813772) [pkgsStatic.haskell.packages.native-bignum.ghc948](https://hydra.nixos.org/eval/1833364?filter=pkgsStatic.haskell.packages.native-bignum.ghc948.random)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813821) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsStatic.haskellPackages.random)
- [ ] [lens](https://hydra.nixos.org/eval/1833364?filter=lens)  ⤴️ 660 | 2398
  - [[🐧✅]](https://hydra.nixos.org/build/358809958) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.lens)
  - [[🐧❗]](https://hydra.nixos.org/build/358813827) [pkgsMusl.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsMusl.haskellPackages.lens)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813764) [pkgsStatic.haskell.packages.native-bignum.ghc948](https://hydra.nixos.org/eval/1833364?filter=pkgsStatic.haskell.packages.native-bignum.ghc948.lens)
  - [[🐧⏳]](https://hydra.nixos.org/build/358813823) [pkgsStatic.haskellPackages](https://hydra.nixos.org/eval/1833364?filter=pkgsStatic.haskellPackages.lens)
- [ ] [hoogle](https://hydra.nixos.org/eval/1833364?filter=hoogle)  ⤴️ 0 | 6
  - [[🐧❗]](https://hydra.nixos.org/build/358805249) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9103.hoogle)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805206) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9125.hoogle)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805386) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9142.hoogle)
  - [[🐧❗]](https://hydra.nixos.org/build/358805743) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc948.hoogle)
  - [[🐧❗]](https://hydra.nixos.org/build/358806205) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc967.hoogle)
  - [[🐧❗]](https://hydra.nixos.org/build/358806192) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc984.hoogle)
  - [[🐧⏳]](https://hydra.nixos.org/build/358809251) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.hoogle)
- [ ] [cabal2nix-unstable](https://hydra.nixos.org/eval/1833364?filter=cabal2nix-unstable) 
  - [[🐧❗]](https://hydra.nixos.org/build/358805246) [haskell.packages.ghc9103](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9103.cabal2nix-unstable)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805217) [haskell.packages.ghc9125](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9125.cabal2nix-unstable)
  - [[🐧⏳]](https://hydra.nixos.org/build/358805368) [haskell.packages.ghc9142](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc9142.cabal2nix-unstable)
  - [[🐧❗]](https://hydra.nixos.org/build/358805695) [haskell.packages.ghc948](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc948.cabal2nix-unstable)
  - [[🐧❗]](https://hydra.nixos.org/build/358805989) [haskell.packages.ghc967](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc967.cabal2nix-unstable)
  - [[🐧❗]](https://hydra.nixos.org/build/358806132) [haskell.packages.ghc984](https://hydra.nixos.org/eval/1833364?filter=haskell.packages.ghc984.cabal2nix-unstable)
  - [[🐧⏳]](https://hydra.nixos.org/build/358807162) [haskellPackages](https://hydra.nixos.org/eval/1833364?filter=haskellPackages.cabal2nix-unstable)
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
