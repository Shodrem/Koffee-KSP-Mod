# Koffee v0.2.1

Fixes optional assembly loading and Contract Configurator contract definitions for KSP 1.12.5.

- Koffee.BRP and KoffeeContracts now depend on Koffee 0.2, matching the core assembly. All three assemblies are version 0.2.1; the core has not been changed to 1.0.
- Station contracts now provide generic descriptions and localized titles for required target data, as required by Contract Configurator 2.13.4. The MaPhyTec clone inherits these fixes.
- Orbital science filters use expressions accepted by CC 2.13.4, preserving experiment technology gates and the installed SSPX laboratory capability selection.
- Telescope surveys compare celestial bodies directly, preserving the introductory destinations and the home-world escape progression rule.

Thanks to celino for reporting the optional assembly dependency mismatch in [issue #1](https://github.com/Shodrem/Koffee-KSP-Mod/issues/1).

## Installation

Close KSP and back up your installation. Download `Koffee-v0.2.1.zip` and its SHA-256 file. Follow `README-INSTALL.txt`: replace the previous Koffee folder and copy this ZIP's GameData into KSP. Keep saves and third-party mods. Do not retain duplicate Koffee DLLs. ModuleManager, HarmonyKSP, BRP and Contract Configurator are installed separately and are not bundled.

## Validation and limits

Release builds of all three assemblies, compiled KSPAssembly/dependency metadata, the installed BRP 0.3.4 API, core checks, 884 scientific checks and 101 contract checks pass on Windows. The contract checks now execute the installed CC 2.13.4 parser, reproduce the original piece-cast and nested string-argument failures, and exercise corrected SSPX selection, experiment technology gates and telescope progression using explicit world fixtures. Scientific checks exclude the Unity research integration test outside the game process.

The user started KSP 1.12.5 on Windows with the final runtime files. Its new KSP.log confirms all three Koffee 0.2.1 assemblies, BRP 0.3.4 selection and successful CC registration of KoffeeOrbitalScience, KoffeeStationTutorial, KoffeeStationBiGEn, KoffeeStationMaPhyTec and KoffeeTelescopeSurvey, without the previous contract errors. Contract generation, completion and save/load gameplay are not claimed as tested. Linux and macOS have not been tested; BRP 0.3.2 from the reporter's setup has not been tested.

The ZIP is based on the verified v0.2.0 release. Models, textures and other unrelated assets are preserved byte for byte. Local development work outside this fix is excluded.
