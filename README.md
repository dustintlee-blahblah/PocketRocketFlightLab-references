# Pocket Rocket Flight Lab — reference library

Public-release reports behind the physics of [Pocket Rocket Flight Lab](https://github.com/dustintlee-blahblah/PocketRocketFlightLab),
kept here so anyone can check the app's methods against their sources. None of these files are part of the app or its
builds. What the app takes from each one is in the app's
[REFERENCES.md](https://github.com/dustintlee-blahblah/PocketRocketFlightLab/blob/main/REFERENCES.md),
[AERODYNAMICS.md](https://github.com/dustintlee-blahblah/PocketRocketFlightLab/blob/main/AERODYNAMICS.md) and
[VALIDATION.md](https://github.com/dustintlee-blahblah/PocketRocketFlightLab/blob/main/VALIDATION.md).

Every document here is a U.S. government report that has been publicly released, and each was checked before it
was added:

- **NACA and NASA reports**: listed on the NASA Technical Reports Server (NTRS) as distribution "Public", with no
  export control (ITAR or EAR). Some NACA Research Memoranda and NASA TM X reports were classified when written in
  the 1950s and 1960s; those were declassified by NASA decades ago, carry the declassification stamp on their
  covers, and are public on NTRS today.
- **Air Force reports** (Missile DATCOM): each is marked "Approved for public release; distribution unlimited" on
  its cover or documentation page.
- **Army handbook** (MIL-HDBK-762): marked "Distribution Statement A. Approved for public release; distribution is
  unlimited."

Works of the U.S. government are not subject to copyright in the United States. Anything whose public release could
not be confirmed from the document itself or its official source is left out, as are copyrighted sources
(Hoerner's *Fluid-Dynamic Drag*, papers by Box, Bishop and Hunt, articles in *High Power Rocketry*, and others).
So are reports by other governments (the UK Aeronautical Research Council's R&M 3465 and CP 921, a National
Research Council of Canada launch report) and NACA RM L56K22, whose NTRS record could not be found. Those are cited
in the app's REFERENCES.md.

## Aerodynamics: drag, lift and center of pressure

| File | Report | Source |
| --- | --- | --- |
| [NACA-TN-3819](reports/NACA-TN-3819_Love_1957_base-pressure-supersonic.pdf) | Love, *Base pressure at supersonic speeds on two-dimensional airfoils and on bodies of revolution with and without fins having turbulent boundary layers*, 1957 | [NTRS 19930084517](https://ntrs.nasa.gov/citations/19930084517) |
| [NACA-R-1307](reports/NACA-R-1307_Pitts-Nielsen-Kaattari_1959_wing-body-tail-lift-CP.pdf) | Pitts, Nielsen and Kaattari, *Lift and center of pressure of wing-body-tail combinations at subsonic, transonic, and supersonic speeds*, 1959 | [NTRS 19930091008](https://ntrs.nasa.gov/citations/19930091008) |
| [NASA-TR-R-100](reports/NASA-TR-R-100_Stoney_1961_zero-lift-drag-collection.pdf) | Stoney, *Collection of zero-lift drag data on bodies of revolution from free-flight investigations*, 1961 | [NTRS 19630004995](https://ntrs.nasa.gov/citations/19630004995) |
| [NACA-RM-L53K17](reports/NACA-RM-L53K17_Stoney_1954_transonic-drag-eight-noses.pdf) | Stoney, *Transonic drag measurements of eight body-nose shapes*, 1954 | [NTRS 19930087953](https://ntrs.nasa.gov/citations/19930087953) |
| [NACA-TN-4370](reports/NACA-TN-4370_Yohner-Hansen_1958_laminar-boundary-layer-similarity-solutions.pdf) | Yohner and Hansen, *Some numerical solutions of similarity equations for three-dimensional laminar incompressible boundary-layer flows*, 1958 | [NTRS 19930085287](https://ntrs.nasa.gov/citations/19930085287) |
| [NASA-TM-84599](reports/NASA-TM-84599_Spearman_1983_wind-tunnels-sounding-rocket-aero.pdf) | Spearman, *The role of wind tunnels in predicting sounding rocket aerodynamics*, 1983 | [NTRS 19830009240](https://ntrs.nasa.gov/citations/19830009240) |
| [NACA-TN-4197](reports/NACA-TN-4197_Martin_1958_flutter-missile-fins.pdf) | Martin, *Summary of flutter experiences as a guide to the preliminary design of lifting surfaces on missiles*, 1958 | [NTRS 19930085030](https://ntrs.nasa.gov/citations/19930085030) |
| [NACA-TN-1319](reports/NACA-TN-1319_Harmon-Swanson_1947_wave-drag-arbitrary-sweep.pdf) | Harmon and Swanson, *Calculations of the supersonic wave drag of nonlifting wings with arbitrary sweepback and aspect ratio: wings swept behind the Mach lines*, 1947 | [NTRS 19930082053](https://ntrs.nasa.gov/citations/19930082053) |
| [NACA-TN-1448](reports/NACA-TN-1448_Margolis_1947_wave-drag-swept-tapered-wings.pdf) | Margolis, *Supersonic wave drag of sweptback tapered wings at zero lift*, 1947 | [NTRS 19930082080](https://ntrs.nasa.gov/citations/19930082080) |
| [NACA-TN-1449](reports/NACA-TN-1449_Harmon_1947_wave-drag-swept-rectangular-wings.pdf) | Harmon, *Theoretical supersonic wave drag of untapered sweptback and rectangular wings at zero lift*, 1947 | [NTRS 19930082081](https://ntrs.nasa.gov/citations/19930082081) |
| [NACA-TN-1672](reports/NACA-TN-1672_Margolis_1948_wave-drag-swept-tapered-mach-lines-behind-max-thickness.pdf) | Margolis, *Supersonic wave drag of nonlifting sweptback tapered wings with Mach lines behind the line of maximum thickness*, 1948 | [NTRS 19930082302](https://ntrs.nasa.gov/citations/19930082302) |
| [NACA-TN-1798](reports/NACA-TN-1798_Margolis_1949_thickness-sideslipping-delta-wing.pdf) | Margolis, *Effect of thickness on the lateral force and yawing moment of a sideslipping delta wing at supersonic speeds*, 1949 | [NTRS 19930082473](https://ntrs.nasa.gov/citations/19930082473) |
| [NACA-TR-1386](reports/NACA-TR-1386_Perkins-Jorgensen-Sommer_1958_nose-shapes-fineness-3.pdf) | Perkins, Jorgensen and Sommer, *Investigation of the drag of various axially symmetric nose shapes of fineness ratio 3 for Mach numbers from 1.24 to 7.4*, 1958 | [NTRS 19930091022](https://ntrs.nasa.gov/citations/19930091022) |
| [NACA-TN-2972](reports/NACA-TN-2972_Jack_1953_conical-boattail-wave-drag.pdf) | Jack, *Theoretical pressure distribution and wave drags for conical boattails*, 1953 | [NTRS 19930083638](https://ntrs.nasa.gov/citations/19930083638) |
| [NACA-TN-4363](reports/NACA-TN-4363_Braslow-Knox_1958_roughness-critical-height.pdf) | Braslow and Knox, *Simplified method for determination of critical height of distributed roughness particles for boundary-layer transition at Mach numbers from 0 to 5*, 1958 | [NTRS 19930085292](https://ntrs.nasa.gov/citations/19930085292) |
| [NASA-TN-D-3579](reports/NASA-TN-D-3579_Braslow-Hicks-Harris_1966_grit-transition-trips.pdf) | Braslow, Hicks and Harris, *Use of grit-type boundary-layer-transition trips on wind-tunnel models*, 1966 | [NTRS 19660026829](https://ntrs.nasa.gov/citations/19660026829) |
| [NASA-TN-D-7369](reports/NASA-TN-D-7369_Stallings-Lamb-Howell_1973_cylinders-in-laminar-boundary-layer.pdf) | Stallings, Lamb and Howell, *Drag characteristics of circular cylinders in a laminar boundary layer at supersonic free-stream velocities*, 1973 | [NTRS 19740003973](https://ntrs.nasa.gov/citations/19740003973) |
| [NASA-CR-145924](reports/NASA-CR-145924_Polak-Werle_1975_supersonic-flow-over-protuberances.pdf) | Polak and Werle, *Numerical study of supersonic turbulent flow over small protuberances*, 1975 | [NTRS 19760006955](https://ntrs.nasa.gov/citations/19760006955) |

## Base pressure, boattails and exhaust jets

| File | Report | Source |
| --- | --- | --- |
| [NACA-RM-L53C02](reports/NACA-RM-L53C02_Love_1953_base-pressure-supersonic.pdf) | Love, *The base pressure at supersonic speeds on two-dimensional airfoils and bodies of revolution (with and without fins) having turbulent boundary layers*, 1953 | [NTRS 20030064135](https://ntrs.nasa.gov/citations/20030064135) |
| [NACA-RM-L51F29](reports/NACA-RM-L51F29_Katz-Stoney_1951_base-pressure-parabolic-bodies.pdf) | Katz and Stoney, *Base pressures measured on several parabolic-arc bodies of revolution in free flight at Mach numbers from 0.8 to 1.4 and at large Reynolds numbers*, 1951 | [NTRS 19930086750](https://ntrs.nasa.gov/citations/19930086750) |
| [NACA-RM-L53I01](reports/NACA-RM-L53I01_Stoney_1953_afterbody-shape-zero-lift-drag.pdf) | Stoney, *Some experimental effects of afterbody shape on the zero-lift drag of bodies for Mach numbers between 0.8 and 1.3*, 1953 | [NTRS 19930087913](https://ntrs.nasa.gov/citations/19930087913) |
| [NACA-RM-L55F09a](reports/NACA-RM-L55F09a_Falanga_1955_jet-exhaust-boattail-drag.pdf) | Falanga, *A free-flight investigation of the effects of simulated sonic turbojet exhaust on the drag of a boattail body with various jet sizes from Mach number 0.87 to 1.50*, 1955 | [NTRS 19930088786](https://ntrs.nasa.gov/citations/19930088786) |
| [NACA-RM-L56A16](reports/NACA-RM-L56A16_Judd-Falanga_1956_propulsive-jet-area-rule.pdf) | Judd and Falanga, *Flight investigation of the effect of a propulsive jet positioned according to the transonic area rule on the drag coefficients of a single-engine delta-wing configuration at Mach numbers from 0.83 to 1.36*, 1956 | [NTRS 19930089355](https://ntrs.nasa.gov/citations/19930089355) |
| [NACA-RM-A57I09](reports/NACA-RM-A57I09_Lee-Summers_1957_sting-interference-ogive-cylinder-boattail.pdf) | Lee and Summers, *Effects of sting-support interference on the drag of an ogive-cylinder body with and without a boattail at 0.6 to 1.4 Mach number*, 1957 | [NTRS 19930089881](https://ntrs.nasa.gov/citations/19930089881) |
| [NACA-RM-L58A27](reports/NACA-RM-L58A27_Nelson-Scott_1958_jet-base-drag-extended-nozzles.pdf) | Nelson and Scott, *Jet effects on the base drag of a cylindrical afterbody with extended nozzles*, 1958 | [NTRS 19930090053](https://ntrs.nasa.gov/citations/19930090053) |
| [NACA-RM-L54C16](reports/NACA-RM-L54C16_deMoraes-Nowitzky_1954_conical-boattails-jet-M1.59.pdf) | de Moraes and Nowitzky, *Experimental effects of propulsive jets and afterbody configurations on the zero-lift drag of bodies of revolution at a Mach number of 1.59*, 1954 | [NTRS 19930088187](https://ntrs.nasa.gov/citations/19930088187) |
| [NACA-TN-3708](reports/NACA-TN-3708_Bromm-Goodwin_1956_seven-boattail-bodies-total-base-friction.pdf) | Bromm and Goodwin, *Investigation at supersonic speeds of the variation with Reynolds number and Mach number of the total, base, and skin-friction drag of seven boattail bodies of revolution designed for minimum wave drag*, 1956 | [NTRS 19930084477](https://ntrs.nasa.gov/citations/19930084477) |
| [NACA-RM-E54D02](reports/NACA-RM-E54D02_Vargo-Englert_1954_nozzle-contour-parabolic-afterbodies.pdf) | Vargo and Englert, *Effect of nozzle contour on drag of parabolic afterbodies*, 1954 | [NTRS 19930088383](https://ntrs.nasa.gov/citations/19930088383) |
| [NACA-RM-E54L14](reports/NACA-RM-E54L14_Baughman_1955_multijet-base-pressure-M1.9.pdf) | Baughman, *Wind-tunnel investigation at Mach 1.9 of multijet-missile base pressures*, 1955 | [NTRS 19930088555](https://ntrs.nasa.gov/citations/19930088555) |
| [NASA-TM-X-1960](reports/NASA-TM-X-1960_Compton-Runckel_1970_jet-effects-boattail-axial-force.pdf) | Compton and Runckel, *Jet effects on the boattail axial force of conical afterbodies at subsonic and transonic speeds*, 1970 | [NTRS 19700013329](https://ntrs.nasa.gov/citations/19700013329) |

## Missile DATCOM and the Army handbook

| File | Report | Source |
| --- | --- | --- |
| [AFWAL-TR-86-3091](reports/AFWAL-TR-86-3091_Vukelich_1988_Missile-DATCOM-vol1-final-report.pdf) | Vukelich, Stoy, Burns, Castillo and Moore, *Missile DATCOM, Volume I – Final report*, 1988 | [DTIC ADA211086](https://apps.dtic.mil/sti/citations/ADA211086) |
| [AFRL-VA-WP-TR-1998-3009](reports/AFRL-VA-WP-TR-1998-3009_Blake_1998_Missile-DATCOM-users-manual-1997.pdf) | Blake, *Missile DATCOM user's manual – 1997 FORTRAN 90 revision*, 1998 | Approved for public release; distribution is unlimited |
| [AFRL-RB-WP-TR-2011-3071](reports/AFRL-RB-WP-TR-2011-3071_Rosema_2011_Missile-DATCOM-users-manual-2011.pdf) | Rosema, Doyle, Auman, Underwood and Blake, *Missile DATCOM user's manual – 2011 revision*, 2011 | Approved for public release; distribution unlimited |
| [AFRL-RQ-WP-TR-2014-0281](reports/AFRL-RQ-WP-TR-2014-0281_Rosema-Doyle_2014_Missile-DATCOM-users-manual-2014.pdf) | Rosema, Doyle and Blake, *Missile Data Compendium (DATCOM) user manual – 2014 revision*, 2014 | [DTIC AD1000581](https://apps.dtic.mil/sti/citations/AD1000581) |
| [MIL-HDBK-762](reports/MIL-HDBK-762_1990_design-of-aerodynamically-stabilized-free-rockets.pdf) | *Design of aerodynamically stabilized free rockets*, U.S. Army Missile Command, 1990 | Distribution statement A |

## Measured rockets (the app's check cases)

| File | Report | Source |
| --- | --- | --- |
| [NACA-RM-A53D02](reports/NACA-RM-A53D02_James-Carros_1953_fin-stabilized-body-M0.6-10.pdf) | James and Carros, *Experimental investigation of the zero-lift drag of a fin-stabilized body of revolution at Mach numbers from 0.6 to 10*, 1953 | [NTRS 19930087740](https://ntrs.nasa.gov/citations/19930087740) |
| [NACA-RM-E50D28](reports/NACA-RM-E50D28_Esenwein_1950_RM-10-M1.49-1.98.pdf) | Esenwein, Obery and Schueller, *Aerodynamic characteristics of NACA RM-10 missile in 8- by 6-foot supersonic wind tunnel at Mach numbers from 1.49 to 1.98, II*, 1950 | [NTRS 19930086134](https://ntrs.nasa.gov/citations/19930086134) |
| [NACA-RM-E51C06](reports/NACA-RM-E51C06_Cohen_1951_afterbody-shape-M1.5-2.pdf) | Cohen, *Aerodynamic characteristics of four bodies of revolution showing some effects of afterbody shape and fineness ratio at free-stream Mach numbers from 1.50 to 1.99*, 1951 | [NTRS 19930086608](https://ntrs.nasa.gov/citations/19930086608) |
| [NACA-RM-E50D10](reports/NACA-RM-E50D10_Luidens-Simon_1950_RM-10-pressures-M1.49-1.98.pdf) | Luidens and Simon, *Aerodynamic characteristics of NACA RM-10 missile in 8- by 6-foot supersonic wind tunnel at Mach numbers from 1.49 to 1.98, I: presentation and analysis of pressure measurements (stabilizing fins removed)*, 1950 | [NTRS 19930086239](https://ntrs.nasa.gov/citations/19930086239) |
| [NACA-RM-L51E18](reports/NACA-RM-L51E18_Welsh-deMoraes_1951_parabolic-cone-cylinder-large-fineness.pdf) | Welsh and deMoraes, *Results of flight tests to determine drag of parabolic and cone-cylinder bodies of very large fineness ratios at supersonic speeds*, 1951 | [NTRS 19930086651](https://ntrs.nasa.gov/citations/19930086651) |
| [NACA-RM-L52B26](reports/NACA-RM-L52B26_Jackson_1952_surface-condition-supersonic-drag.pdf) | Jackson, *Flight measurements of the effects of surface condition on the supersonic drag of fin-stabilized parabolic bodies of revolution*, 1952 | [NTRS 19930087079](https://ntrs.nasa.gov/citations/19930087079) |
| [NACA-RM-E53I04](reports/NACA-RM-E53I04_Messing-Rabb-Disher_1953_air-launched-cone-cylinder-M5.pdf) | Messing, Rabb and Disher, *Preliminary drag and heat-transfer data obtained from air-launched cone-cylinder test vehicle over Mach number range from 1.5 to 5.18*, 1953 | [NTRS 19930088050](https://ntrs.nasa.gov/citations/19930088050) |
| [NASA-TN-D-4821](reports/NASA-TN-D-4821_Compton_1968_recessed-bases-conical-afterbodies.pdf) | Compton, *Effect on base drag of recessing the bases of conical afterbodies at subsonic and transonic speeds*, 1968 | [NTRS 19680027582](https://ntrs.nasa.gov/citations/19680027582) |
| [NASA-TN-D-3182](reports/NASA-TN-D-3182_Yuska_1966_wedge-fin-sounding-rocket-stability.pdf) | Yuska, *Static aerodynamic characteristics of a rocket vehicle with thick wedge fins and sweptback leading and trailing edges*, 1966 | [NTRS 19660004864](https://ntrs.nasa.gov/citations/19660004864) |
| [NACA-RM-L52J21a](reports/NACA-RM-L52J21a_Love-ODonnell_1952_base-pressure-with-and-without-fins.pdf) | Love and O'Donnell, *Investigations at supersonic speeds of the base pressure on bodies of revolution with and without sweptback stabilizing fins*, 1952 | [NTRS 19930087533](https://ntrs.nasa.gov/citations/19930087533) |
| [NACA-RM-L54A27](reports/NACA-RM-L54A27_Piland-Putland_1954_blunt-nose-shapes-M0.7-1.3.pdf) | Piland and Putland, *Zero-lift drag of several conical and blunt nose shapes obtained in free flight at Mach numbers of 0.7 to 1.3*, 1954 | [NTRS 19930089303](https://ntrs.nasa.gov/citations/19930089303) |
| [NACA-RM-L54E13](reports/NACA-RM-L54E13_Kurbjun_1954_free-fall-body-stability-transonic.pdf) | Kurbjun, *Longitudinal stability and drag characteristics of a fin-stabilized body of revolution with a fineness ratio of 12 as measured by the free-fall method*, 1954 | [NTRS 19930088099](https://ntrs.nasa.gov/citations/19930088099) |
| [NACA-RM-L51L03](reports/NACA-RM-L51L03_Stoney_1952_convergent-afterbody-pressures-M0.6-1.9.pdf) | Stoney, *Pressure distributions at Mach numbers from 0.6 to 1.9 measured in free flight on a parabolic body of revolution with sharply convergent afterbody*, 1952 | [NTRS 19930087950](https://ntrs.nasa.gov/citations/19930087950) |
| [NACA-RM-L52D29](reports/NACA-RM-L52D29_Hopko-Sandahl_1952_wing-drag-to-M2.6.pdf) | Hopko and Sandahl, *Free-flight investigation of the zero-lift drag of several wings at supersonic Mach numbers extending to 2.6*, 1952 | [NTRS 19930086997](https://ntrs.nasa.gov/citations/19930086997) |
| [NACA-RM-L56C13](reports/NACA-RM-L56C13_Jackson_1956_wing-drag-M1.4-3.8.pdf) | Jackson, *Free-flight measurements of the zero-lift drag of several wings at Mach numbers from 1.4 to 3.8*, 1956 | [NTRS 19930089113](https://ntrs.nasa.gov/citations/19930089113) |
| [NACA-RM-L50D26](reports/NACA-RM-L50D26_Schult_1950_60deg-delta-wing-body-drag.pdf) | Schult, *Comparison of large-scale flight measurements of zero-lift drag at Mach numbers from 0.9 to 1.7 of two wing-body combinations having similar 60° triangular wings with NACA 65A003 sections*, 1950 | [NTRS 19930086439](https://ntrs.nasa.gov/citations/19930086439) |
| [NACA-TN-2944](reports/NACA-TN-2944_Evans_1953_RM-10-zero-lift-drag-tunnels-and-flight.pdf) | Evans, *The zero-lift drag of a slender body of revolution (NACA RM-10 research model) as determined from tests in several wind tunnels and in flight at supersonic speeds*, 1953 | [NTRS 19930083685](https://ntrs.nasa.gov/citations/19930083685) |
| [NACA-RM-L56G24](reports/NACA-RM-L56G24_Gillespie_1956_ballistic-missile-model-supersonic.pdf) | Gillespie, *Supersonic investigation of the lift, drag, static stability, and hinge-moment characteristics of a rocket-powered model of a ballistic-missile configuration*, 1956 | [NTRS 19690093428](https://ntrs.nasa.gov/citations/19690093428) |
| [NASA-TN-D-4013](reports/NASA-TN-D-4013_Ferris_1967_Arcas-M0.6-1.2.pdf) | Ferris, *Static stability investigation of a single-stage sounding rocket at Mach numbers from 0.60 to 1.20*, 1967 | [NTRS 19670020050](https://ntrs.nasa.gov/citations/19670020050) |
| [NASA-TN-D-4014](reports/NASA-TN-D-4014_Babb-Fuller_1967_Arcas-M1.5-4.63.pdf) | Babb and Fuller, *Static stability investigation of a sounding-rocket vehicle at Mach numbers from 1.50 to 4.63*, 1967 | [NTRS 19670020031](https://ntrs.nasa.gov/citations/19670020031) |
| [NASA-TM-X-653](reports/NASA-TM-X-653_Jorgensen_1962_flares-vs-fins.pdf) | Jorgensen, Spahr and Hill, *Comparison of the effectiveness of flares with that of fins for stabilizing low-fineness-ratio bodies at Mach numbers from 0.6 to 5.8*, 1962 | [NTRS 19720065133](https://ntrs.nasa.gov/citations/19720065133) |
| [NASA-TM-X-677](reports/NASA-TM-X-677_Pierpont_1962_two-stage-fin-interference-transonic.pdf) | Pierpont, *Preliminary investigation of interference effects of multicoplanar fins on a two-stage rocket launch vehicle with winged spacecraft at transonic speeds*, 1962 | [NTRS 19660024055](https://ntrs.nasa.gov/citations/19660024055) |
| [NASA-TR-R-474](reports/NASA-TR-R-474_Jorgensen_1977_slender-bodies-high-angles-of-attack.pdf) | Jorgensen, *Prediction of static aerodynamic characteristics for slender bodies alone and with lifting surfaces to very high angles of attack*, 1977 | [NTRS 19770026166](https://ntrs.nasa.gov/citations/19770026166) |
| [NASA-TM-2005-213541](reports/NASA-TM-2005-213541_Allen_2005_strakes-tail-fins-M0.6-4.63.pdf) | Allen, *Aerodynamics of an axisymmetric missile concept having cruciform strakes and in-line tail fins from Mach 0.60 to 4.63*, 2005 (digital data: [NTRS 20050165156](https://ntrs.nasa.gov/citations/20050165156)) | [NTRS 20050160470](https://ntrs.nasa.gov/citations/20050160470) |
| [NACA-TN-3081](reports/NACA-TN-3081_Piland_1954_AGARD-model-2-delta-wing-body-drag.pdf) | Piland, *The zero-lift drag of a 60° delta-wing-body combination (AGARD model 2) obtained from free-flight tests between Mach numbers of 0.8 and 1.7*, 1954 | [NTRS 19930083783](https://ntrs.nasa.gov/citations/19930083783) |
| [NACA-TN-3550](reports/NACA-TN-3550_Morrow_1955_trailing-edge-thickness-wing-drag.pdf) | Morrow, *Measurements of the effect of trailing-edge thickness on the zero-lift drag of thin low-aspect-ratio wings*, 1955 | Supersedes NACA RM L50F26 |
| [NACA-TN-3650](reports/NACA-TN-3650_Welsh_1956_60deg-delta-wing-drag.pdf) | Welsh, *Results of a flight investigation to determine the zero-lift drag characteristics of a 60° delta wing with NACA 65-006 airfoil section and various double-wedge sections at Mach numbers from 0.7 to 1.6*, 1956 | [NTRS 19930084426](https://ntrs.nasa.gov/citations/19930084426) |
| [NACA-TN-3697](reports/NACA-TN-3697_Pittel_1956_taper-swept-wings-zero-lift-drag.pdf) | Pittel, *Flight tests at supersonic speeds to determine the effect of taper on the zero-lift drag of sweptback low-aspect-ratio wings*, 1956 | [NTRS 19930084447](https://ntrs.nasa.gov/citations/19930084447) |
| [NACA-RM-L50I08a](reports/NACA-RM-L50I08a_Hart_1950_nose-bluntness-fin-stabilized-bodies.pdf) | Hart, *Flight investigation at Mach numbers from 0.8 to 1.5 to determine the effects of nose bluntness on the total drag of two fin-stabilized bodies of revolution*, 1950 | [NTRS 19930086389](https://ntrs.nasa.gov/citations/19930086389) |
| [NACA-RM-L50E19a](reports/NACA-RM-L50E19a_Morrow-Katz_1950_blunt-trailing-edge-diamond-circular-arc-airfoils.pdf) | Morrow and Katz, *Flight investigation at Mach numbers from 0.6 to 1.7 to determine drag and base pressures on a blunt-trailing-edge airfoil and drag of diamond and circular-arc airfoils at zero lift*, 1950 | [NTRS 19930086166](https://ntrs.nasa.gov/citations/19930086166) |
| [NACA-RM-L51A15](reports/NACA-RM-L51A15_Schult_1951_unswept-hexagonal-wing-zero-lift-drag-M0.8-1.6.pdf) | Schult, *Large-scale flight measurements of zero-lift drag at Mach numbers from 0.8 to 1.6 of a wing-body combination having an unswept 4.5-percent-thick wing with modified hexagonal sections*, 1951 | [NTRS 19930086620](https://ntrs.nasa.gov/citations/19930086620) |
| [NACA-RM-L53C31](reports/NACA-RM-L53C31_Kurbjun-Thompson_1953_wing-body-interference-free-fall.pdf) | Kurbjun and Thompson, *Free-fall measurements of the effects of wing-body interference on the transonic drag characteristics of swept-wing-slender-body configurations*, 1953 | [NTRS 19930087730](https://ntrs.nasa.gov/citations/19930087730) |
| [NACA-RM-L55H02](reports/NACA-RM-L55H02_Hoffman_1955_RM-10-power-on-power-off-drag.pdf) | Hoffman, *Free-flight tests to determine the power-on and power-off pressure distribution and drag of the NACA RM-10 research vehicle at large Reynolds numbers between Mach numbers 0.8 and 3.0*, 1955 | [NTRS 19930088951](https://ntrs.nasa.gov/citations/19930088951) |
| [NACA-RM-L54I03](reports/NACA-RM-L54I03_Macauley-Feller_1954_RM-10-hypersonic-tunnel.pdf) | Macauley and Feller, *An investigation of the characteristics of the NACA RM-10 (with and without fins) in the Langley 11-inch hypersonic tunnel at a Mach number of 6.9*, 1954 | [NTRS 19930090335](https://ntrs.nasa.gov/citations/19930090335) |
| [NASA-TM-X-1684](reports/NASA-TM-X-1684_Jernell_1968_Tomahawk-M2.3-4.63.pdf) | Jernell, *Aerodynamic characteristics of 0.25-scale model of Tomahawk launch vehicle at Mach numbers from 2.30 to 4.63*, 1968 (figure scans reduced to 200 dpi grayscale to keep the file under GitHub's 100 MB limit) | [NTRS 19690001401](https://ntrs.nasa.gov/citations/19690001401) |
| [NASA-TM-X-1771](reports/NASA-TM-X-1771_Jernell_1969_Cajun-antenna-effects-M2.3-4.63.pdf) | Jernell, *Antenna effects on the aerodynamic characteristics of a 0.410-scale model of the Cajun rocket at Mach numbers from 2.30 to 4.63*, 1969 | [NTRS 19690011744](https://ntrs.nasa.gov/citations/19690011744) |
| [NASA-TN-D-2009](reports/NASA-TN-D-2009_Baber-Booth-Lanford_1963_smoke-trail-vehicle.pdf) | Baber, Booth, Lanford and Perry, *Development of a smoke-trail vehicle for application to windshear measurements up to 80,000 feet*, 1963 | [NTRS 19630013801](https://ntrs.nasa.gov/citations/19630013801) |

## Sounding rocket programs

| File | Report | Source |
| --- | --- | --- |
| [NASA-TM-X-55123](reports/NASA-TM-X-55123_Pressly_1965_sounding-rockets.pdf) | Pressly, *Sounding rockets*, 1965 | [NTRS 19650006344](https://ntrs.nasa.gov/citations/19650006344) |
| [NASA-TM-X-55282](reports/NASA-TM-X-55282_Hawks_1965_Nike-Cajun-Nike-Apache-rolling-motion.pdf) | Hawks, *A theoretical investigation of the rolling motion of the Nike Cajun and Nike Apache rocket vehicles*, 1965 | [NTRS 19650022971](https://ntrs.nasa.gov/citations/19650022971) |
