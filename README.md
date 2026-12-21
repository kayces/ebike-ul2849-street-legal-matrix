# E-Bike UL 2849, Street-Legal & Theft Insurance Lock Matrix

Open compliance dataset auditing **41 direct-to-consumer (DTC) electric bikes** against **UL 2849 / UL 2271 / EN 15194** electrical safety standards, **12 US, UK, EU & Australian street-legal rulebooks**, and **14 e-bike theft insurer mandatory lock policies (9 ART-2/3/4 & Sold Secure Gold/Diamond certified locks)**.

> **Want an instant PASS / FAIL road-legality or insurance claim-void verdict for your exact e-bike or European e-scooter?**
> - Road & UL 2849 Checker: **[StreetLegalEBike Compliance & UL 2849 Checker](https://ebike-legal.web-tools-box.com/)**
> - Theft Insurance Lock Checker: **[English (`/insurance-locks/`)](https://ebike-legal.web-tools-box.com/insurance-locks/)** · **[Dutch ART-2 & Insteekketting (`/nl/verzekering-slot/`)](https://ebike-legal.web-tools-box.com/nl/verzekering-slot/)** · **[German EUR 49 Invoice (`/de/versicherung-schloss/`)](https://ebike-legal.web-tools-box.com/de/versicherung-schloss/)** · **[French FUB 2-Roues (`/fr/assurance-antivol/`)](https://ebike-legal.web-tools-box.com/fr/assurance-antivol/)**
> - 2027 European E-Scooter KBA ABE / Spain DGT VMP / NL RDW Checker: **[English (`/escooters/`)](https://ebike-legal.web-tools-box.com/escooters/)** · **[Deutsch ABE (`/de/e-scooter-zulassung-abe/`)](https://ebike-legal.web-tools-box.com/de/e-scooter-zulassung-abe/)** · **[Español DGT 2027 (`/es/patinetes-electricos-dgt-certificado-vmp/`)](https://ebike-legal.web-tools-box.com/es/patinetes-electricos-dgt-certificado-vmp/)** · **[Nederlands RDW (`/nl/elektrische-step-rdw-wetgeving/`)](https://ebike-legal.web-tools-box.com/nl/elektrische-step-rdw-wetgeving/)** · **[Français EDPM (`/fr/trottinette-electrique-edpm-assurance/`)](https://ebike-legal.web-tools-box.com/fr/trottinette-electrique-edpm-assurance/)**

## Dataset Files

| File | Description |
|---|---|
| [`bikes-compliance.json`](./bikes-compliance.json) / [`bikes-compliance.csv`](./bikes-compliance.csv) | 41 audited DTC e-bikes (Tenways, Velotric, Aventon, Fiido, Lectric, Himiway, Engwe, Ouxi, QMWheel, Phatfour, Brekr, Knaap, and more) with NRTL lab verification, EN 15194 status, US/EU motor wattage & throttle specs |
| [`jurisdictions-rules.json`](./jurisdictions-rules.json) / [`jurisdictions-rules.csv`](./jurisdictions-rules.csv) | 12 regional rulebooks (NYC Local Law 39, California AB 1774 / SB 1271, UK EAPC, Germany StVZO, Netherlands Rollerbank, France VAE, Sweden/Finland, Australia, and US states) |
| [`insurers-lock-rules.json`](./insurers-lock-rules.json) / [`insurers-lock-rules.csv`](./insurers-lock-rules.csv) | 14 NL, UK, DE, FR & US insurer theft-claim lock mandates (Dutch 2nd independent ART-2 vs banned plug-in chains, UK Sold Secure Gold £1,500 RRP threshold, German EUR 49 invoice rule, French FUB 2-Roues + FNUCI Bicycode) |
| [`certified-locks.csv`](./certified-locks.csv) | 9 ART-2/3/4, Sold Secure Gold/Diamond, VdS & FUB 2-Roues locks including ceramic/graphene anti-angle-grinder U-locks (Litelok X1/X3, Hiplok D1000/DX1000) |

## Exposing the `"UL-Certified Cells"` Weasel-Word Trap

Many low-cost e-bike listings advertise *"UL-certified battery cells"*, *"UL-tested"*, or *"UL 2271 battery pack"* while omitting **whole-system NRTL UL 2849 certification** (covering battery + BMS + charger + motor controller + wiring harness together). Under **NYC Local Law 39** and strict apartment lease policies, cell-only or battery-only claims do **not** satisfy UL 2849 compliance.

- Read the full forensic breakdown: [Fake UL 2849 Weasel Words Explained](https://ebike-legal.web-tools-box.com/guides/fake-ul-2849-weasel-words/)
- EU/UK enforcement guide: [Netherlands & UK Fatbike Dynamometer Crackdown](https://ebike-legal.web-tools-box.com/guides/netherlands-uk-fatbike-dynamometer-crackdown/)
- Insurance & liability guide: [750W Speed Unlock & Insurance Denial Risks](https://ebike-legal.web-tools-box.com/guides/750w-speed-unlock-insurance-denial/)

## Theft Insurance Mandatory Lock Rules (14 Insurers Audited)

Over 30% of denied European & UK e-bike theft claims fail on a technical lock exclusion—such as clicking a plug-in chain (*insteekketting*) into a Dutch ring lock instead of carrying a 2nd independent ART-2 lock ([check NL rules](https://ebike-legal.web-tools-box.com/nl/verzekering-slot/)), or using a Sold Secure Silver lock on an e-bike whose undiscounted RRP exceeds £1,500 ([check UK/EU/US rules](https://ebike-legal.web-tools-box.com/insurance-locks/)).

| Insurer | Market | Primary Lock Mandate | Policy Fine-Print & 0%-Payout Trap |
|---|---|---|---|
| [ENRA (NL E-Bike & Fatbike)](https://ebike-legal.web-tools-box.com/nl/verzekering-slot/) | `NL` | 2x Indep. ART-2 (No Plug-In Chain) | ENRA mandates a primary ART-2 ring lock PLUS a 2nd independent ART-2 lock anchored to a fixed object (plug-in insteekketting chains are rejected = 0% payout). Fatbikes and e-bikes ≥€4,500 require an active Kiwa SCM GPS tracker. |
| [Kingpolis (NL Doorlopend)](https://ebike-legal.web-tools-box.com/nl/verzekering-slot/) | `NL` | 2x Indep. ART-2 (No Plug-In Chain) | Kingpolis enforces two independent ART-2 certified locks (anchoring the frame to the fixed world) on e-bikes; plug-in ring-lock chains do NOT count as a second lock. E-bikes ≥€4,500 & accepted fatbike tiers require Kiwa SCM track & trace. |
| [ANWB Fietsverzekering (Unigarant)](https://ebike-legal.web-tools-box.com/nl/verzekering-slot/) | `NL` | 2x Indep. ART-2 (No Plug-In Chain) | ANWB (underwritten by Unigarant) mandates a 2nd independent ART-2 lock securing the e-bike to a fixed object (insteekketting rejected), all original keys (at least one showing wear marks), and Kiwa SCM GPS above €4,500 or on Connected fatbike policies. |
| [Unigarant/Centraal Beheer (NL)](https://ebike-legal.web-tools-box.com/nl/verzekering-slot/) | `NL` | 2x Indep. ART-2 (No Plug-In Chain) | Unigarant & Centraal Beheer require two independent ART-2 locks (key numbers recorded on policy), anchoring to a fixed object, zero speed-tuning (>25 km/h = 0% payout), and active Kiwa SCM tracking on fatbike/€4,500+ policies. |
| [Bikmo (UK Cycle Insurance)](https://ebike-legal.web-tools-box.com/insurance-locks/) | `UK` | Sold Secure Gold | Bikmo grades locks strictly against your e-bike's undiscounted as-new RRP: £251–£1,500 requires Sold Secure Silver; ANY bike over £1,500 (£1,501+ including accessories) requires Sold Secure Gold or Diamond locked through the frame to an immovable object. |
| [Laka (UK Collective Insurance)](https://ebike-legal.web-tools-box.com/insurance-locks/) | `UK` | Sold Secure Gold | Laka UK mandates at least a Sold Secure Gold (or Sold Secure Diamond) lock across insured e-bikes, securing the frame to an immovable object whenever unattended away from home—plus proof of lock ownership (receipt or photo). |
| [Pedalsure (UK)](https://ebike-legal.web-tools-box.com/insurance-locks/) | `UK` | Sold Secure Gold | Pedalsure steps up to mandatory Sold Secure Gold (or Diamond) once insured value reaches £1,000–£1,500+, requiring the frame (not just a quick-release wheel!) to be locked to an immovable object. |
| [Sundays Insurance (UK)](https://ebike-legal.web-tools-box.com/insurance-locks/) | `UK` | Sold Secure Gold | Sundays UK enforces hardened-steel Sold Secure rated locks scaled by bike tier (Gold/Diamond for ≥£1,500 e-bikes), minimum RRP & receipt proof, and locking the frame to an immovable object. |
| [ADAC Fahrrad- & E-Bike-Schutz (DE)](https://ebike-legal.web-tools-box.com/de/versicherung-schloss/) | `DE` | Min. EUR 49 Invoice | ADAC Germany requires an independent lock with a proven minimum purchase price of €49 (keep the original invoice!) AND locking the frame to a fixed immovable object (anschließen—a frame-only ring lock voids the claim). |
| [Alteos/AXA E-Bike-Versicherung (DE)](https://ebike-legal.web-tools-box.com/de/versicherung-schloss/) | `DE` | Min. EUR 45 Invoice | Alteos mandates a lock with a minimum retail value of €45–€50 (invoice kept!) anchoring the e-bike to a fixed object; a standalone Rahmenschloss (frame ring lock) without anchoring outside is explicitly invalid. |
| [hepster E-Bike-Versicherung (DE)](https://ebike-legal.web-tools-box.com/de/versicherung-schloss/) | `DE` | Min. EUR 50 Invoice | hepster requires securing the frame to an immovable object with a value-appropriate branded security lock (≥€50 VdS/ART-2/Sold Secure recommended with receipt; thin cable locks risk gross-negligence cuts). |
| [WERTGARANTIE Komplettschutz (DE)](https://ebike-legal.web-tools-box.com/de/versicherung-schloss/) | `DE` | Min. EUR 50 Invoice | WERTGARANTIE requires locking the e-bike to a fixed anchor using an independent security lock (≥€50/VdS/ART class, original invoice kept)—even inside shared apartment basements! |
| [Assurance VAE France (MAIF/Laka FR/Qover/Sharelock)](https://ebike-legal.web-tools-box.com/fr/assurance-antivol/) | `FR` | FUB 2-Roues / SRA + FNUCI | French VAE insurers enforce a strict 3-part rule: (1) FUB '2 Roues' or SRA certified U-lock/heavy lock (invoice kept); (2) frame attached to a fixed point (point fixe); and (3) mandatory FNUCI anti-theft ID marking (Bicycode/Paravol/Recobike). |
| [Velosurance/Markel (US E-Bike Policy)](https://ebike-legal.web-tools-box.com/insurance-locks/) | `US` | Sold Secure Gold | Velosurance (Markel) requires locking your e-bike frame to an immovable object away from home with a hardened U-lock or heavy chain—standalone cable locks fail underwriting standards, and claims adjusters look for physical proof of a forcefully defeated lock. |

## Certified Anti-Angle-Grinder & ART / Sold Secure Locks (9 Models)

| Lock Model | Stichting ART | Sold Secure | Anti-Angle-Grinder | Fatbike Frame Fit | Weight | Typical Price |
|---|---|---|---|---|---|---|
| **Litelok X1** | `ART-4` | Sold Secure Diamond | Yes | Yes | 1.7 kg | EUR 179 / USD 259 |
| **Litelok X3** | `ART-4` | Sold Secure Diamond | Yes | Yes | 2.2 kg | EUR 299 / USD 429 |
| **Hiplok D1000** | `ART-4` | Sold Secure Diamond | Yes | Slim/Std | 1.9 kg | EUR 279 / USD 300 |
| **Hiplok DX1000** | `ART-4` | Sold Secure Diamond | Yes | Yes | 2.6 kg | EUR 349 / USD 350 |
| **ABUS Granit XPlus 540** | `ART-3` | Sold Secure Diamond | No | Yes | 1.65 kg | EUR 115 / USD 139 |
| **ABUS BORDO Granit XPlus 6500** | `ART-2` | Sold Secure Gold | No | Yes | 1.76 kg | EUR 129 / USD 159 |
| **Kryptonite New York Fahgettaboudit Mini** | `ART-4` | Sold Secure Diamond | No | Slim/Std | 2.06 kg | EUR 129 / USD 143 |
| **Kryptonite Evolution Series 4 1090 Chain** | `ART-2` | Sold Secure Gold | No | Yes | 2.77 kg | EUR 95 / USD 105 |
| **AXA Linq 100 (ART-2 Standard)** | `ART-2` | Sold Secure Silver | No | Yes | 2.6 kg | EUR 65 / USD 75 |

## 12-Jurisdiction Legal Thresholds

| Jurisdiction | Region | Primary Statute | Max Continuous Power | Speed Cap | UL 2849 Required | EN 15194 Road |
|---|---|---|---|---|---|---|
| [New York City](https://ebike-legal.web-tools-box.com/laws/nyc/) | `US` | NYC Local Law 39 of 2023; NYS VTL § 102-c; NYC DOT Traffic Rules § 4-12 | 750W | 25 mph / 40 km/h | Yes | No |
| [California](https://ebike-legal.web-tools-box.com/laws/california/) | `US` | California Vehicle Code § 312.5; SB 1271 (eff. Jan 1, 2026 / Jan 1, 2028); AB 1774 | 750W | 28 mph / 45 km/h | Yes | No |
| [New Jersey](https://ebike-legal.web-tools-box.com/laws/new-jersey/) | `US` | N.J.S.A. 39:4-14.16; NJMVC Motorized Bicycle & Low-Speed E-Bike Framework | 750W | 20 mph / 32 km/h | No | No |
| [Massachusetts](https://ebike-legal.web-tools-box.com/laws/massachusetts/) | `US` | M.G.L. c. 90 § 1; M.G.L. c. 85 § 11B¾ | 750W | 20 mph / 32 km/h | No | No |
| [Florida](https://ebike-legal.web-tools-box.com/laws/florida/) | `US` | Florida Statutes § 316.003(23) & § 316.20655 | 750W | 28 mph / 45 km/h | No | No |
| [Texas](https://ebike-legal.web-tools-box.com/laws/texas/) | `US` | Texas Transportation Code Chapter 664 & § 551.106 | 750W | 28 mph / 45 km/h | No | No |
| [United Kingdom](https://ebike-legal.web-tools-box.com/laws/uk/) | `UK` | Electrically Assisted Pedal Cycles (Amendment) Regulations 2015; Road Traffic Act 1988 § 165A | 250W | 15.5 mph / 25 km/h | No | Yes |
| [Germany](https://ebike-legal.web-tools-box.com/laws/germany/) | `EU` | StVG § 1 Abs. 3 & § 21; StVZO; Pflichtversicherungsgesetz (PflVersG); EU Reg 168/2013 | 250W | 15.5 mph / 25 km/h | No | Yes |
| [Netherlands](https://ebike-legal.web-tools-box.com/laws/netherlands/) | `EU` | Wegenverkeerswet 1994; Regeling voertuigen; EU Reg 168/2013 (EN 15194) | 250W | 15.5 mph / 25 km/h | No | Yes |
| [France](https://ebike-legal.web-tools-box.com/laws/france/) | `EU` | Code de la route Art. R311-1 (6.11), Art. L317-1 & Art. L317-5; EN 15194 | 250W | 15.5 mph / 25 km/h | No | Yes |
| [Sweden & Finland](https://ebike-legal.web-tools-box.com/laws/sweden-finland/) | `EU` | Sweden: Transportstyrelsen (Lag om vägtrafikdefinitioner); Finland: Traficom Ajoneuvolaki & Liikennevakuutuslaki | 250W | 15.5 mph / 25 km/h | No | Yes |
| [Australia](https://ebike-legal.web-tools-box.com/laws/australia/) | `AU` | NSW Gas and Electricity (Consumer Safety) Reg; NSW Road Rules 2014; EN 15194 / AS 15194 | 250W | 15.5 mph / 25 km/h | Yes | Yes |

## Audited E-Bike Compliance Table (41 Models)

| Model | UL 2849 Certification (Lab) | EN 15194 | US Spec | EU Spec | Throttle |
|---|---|---|---|---|---|
| [Tenways CGO600 Pro](https://ebike-legal.web-tools-box.com/bike/tenways-cgo600-pro/) | Full-System UL 2849 + UL 2271 (US) & EN 15194 (EU) (UL / SGS NRTL (US CGO Series) & EN 15194 (EU)) | Yes | 350W / Class 1 | 250W / 25 km/h | none |
| [Tenways CGO009](https://ebike-legal.web-tools-box.com/bike/tenways-cgo009/) | EN 15194 Certified (EU/UK) — Verify UL 2849 for NYC (EN 15194 Accredited Lab (EU); Not on primary US UL 2849 list) | Yes | 250W / Class 1 (Import) | 250W / 25 km/h | none |
| [Tenways AGO X](https://ebike-legal.web-tools-box.com/bike/tenways-ago-x/) | CE & EN 15194 Certified (No UL 2849 per Tenways Docs) (EN 15194 / CE Accredited Lab (No UL 2849 listing)) | Yes | 250W / Class 1 | 250W / 25 km/h | none |
| [Tenways Cargo One](https://ebike-legal.web-tools-box.com/bike/tenways-cargo-one/) | EN 15194 Certified (EU/UK/CA SB 1271) — Verify UL for NYC (EN 15194 Accredited Lab (Verify US dealer UL 2849 cert for NYC)) | Yes | 250W / Class 1 | 250W / 25 km/h | none |
| [Velotric Discover 1 Plus](https://ebike-legal.web-tools-box.com/bike/velotric-discover-1-plus/) | Verified Full-System UL 2849 + UL 2271 (UL Solutions (NRTL)) | No | 500W / Class 2 (Adjustable to Class 3) | 500W / 45 km/h | full_20 |
| [Velotric Discover 2](https://ebike-legal.web-tools-box.com/bike/velotric-discover-2/) | Verified Full-System UL 2849 + UL 2271 (UL Solutions (NRTL)) | No | 750W / Class 2 (Adjustable to Class 3) | 750W / 45 km/h | full_20 |
| [Velotric Fold 1](https://ebike-legal.web-tools-box.com/bike/velotric-fold-1/) | Verified Full-System UL 2849 + UL 2271 (UL Solutions (NRTL)) | No | 750W / Class 1 / Class 2 / Class 3 (Removable Throttle) | 750W / 45 km/h | removable_20 |
| [Velotric Nomad 1 Plus](https://ebike-legal.web-tools-box.com/bike/velotric-nomad-1-plus/) | Verified Full-System UL 2849 + UL 2271 (UL Solutions (NRTL)) | No | 750W / Class 2 (Adjustable to Class 3) | 750W / 45 km/h | full_20 |
| [Velotric T1 ST Plus](https://ebike-legal.web-tools-box.com/bike/velotric-t1-st-plus/) | Verified Full-System UL 2849 + UL 2271 (UL Solutions (NRTL)) | No | 350W / Class 1 / Class 3 (No Throttle) | 350W / 45 km/h | none |
| [Aventon Level.2](https://ebike-legal.web-tools-box.com/bike/aventon-level-2/) | Verified Full-System UL 2849 + UL 2271 (TÜV Rheinland) (TÜV Rheinland North America (cTUVus NRTL)) | No | 500W / Class 2 (App-Adjustable to Class 3) | 500W / 45 km/h | full_20 |
| [Aventon Pace 500.3](https://ebike-legal.web-tools-box.com/bike/aventon-pace-500-3/) | Verified Full-System UL 2849 + UL 2271 (TÜV Rheinland) (TÜV Rheinland North America (cTUVus NRTL)) | No | 500W / Class 2 (App-Adjustable to Class 3) | 500W / 45 km/h | full_20 |
| [Aventon Abound](https://ebike-legal.web-tools-box.com/bike/aventon-abound/) | Verified Full-System UL 2849 + UL 2271 (TÜV Rheinland) (TÜV Rheinland North America (cTUVus NRTL)) | No | 750W / Class 2 | 750W / 32 km/h | full_20 |
| [Aventon Ramblas](https://ebike-legal.web-tools-box.com/bike/aventon-ramblas/) | Verified Full-System UL 2849 + UL 2271 (TÜV Rheinland) (TÜV Rheinland North America (cTUVus NRTL)) | No | 250W / Class 1 | 250W / 32 km/h | none |
| [Fiido C11](https://ebike-legal.web-tools-box.com/bike/fiido-c11/) | EN 15194 (EU) — Partial/Batch-Dependent UL (Verify NYC Sticker) (EN 15194 CE (EU); Newer C11 Pro batches carry UL branding — verify physical NRTL mark) | Yes | 500W / Class 2 / Unlockable | 250W / 25 km/h | full_20 |
| [Fiido C21](https://ebike-legal.web-tools-box.com/bike/fiido-c21/) | EN 15194 Certified (EU/UK/AU) — No Full UL 2849 Listing (EN 15194 / CE / UN38.3 (No NYC UL 2849 NRTL cert)) | Yes | 250W / Class 1 | 250W / 25 km/h | none |
| [Fiido Titan](https://ebike-legal.web-tools-box.com/bike/fiido-titan/) | UL 2849 + UL 2271 (US Flagship) & EN 15194 (EU 250W) (UL 2849 / UL 2271 Listed (US Titan) & EN 15194 (EU Edition)) | Yes | 750W / Class 2 (Unlockable to Class 3) | 250W / 25 km/h | full_20 |
| [Fiido T1 Pro](https://ebike-legal.web-tools-box.com/bike/fiido-t1-pro/) | No Full-System UL 2849 (Legacy Model — Superseded by Fiido T2) (Legacy CE / Component Docs Only (No verified full-system UL 2849)) | No | 750W / Class 2 / Unlocked 28 mph | 250W / 25 km/h | full_28 |
| [Fiido T2](https://ebike-legal.web-tools-box.com/bike/fiido-t2/) | UL 2849 + UL 2271 Certified (US) & EN 15194 (EU 250W) (UL 2849 / UL 2271 (US 998Wh Pack) & EN 15194 (EU 250W)) | Yes | 750W / Class 2 (Unlockable to 25 mph) | 250W / 25 km/h | full_20 |
| [Fiido M1 Pro](https://ebike-legal.web-tools-box.com/bike/fiido-m1-pro/) | EN 15194 (EU 250W) — No Verified Full-System UL 2849 (CE / EN 15194 / UN38.3 (Lacks verified NYC UL 2849 NRTL listing)) | Yes | 500W / Class 2 / Unlocked 25 mph | 250W / 25 km/h | full_20 |
| [Fiido D3 Pro](https://ebike-legal.web-tools-box.com/bike/fiido-d3-pro/) | CE / EN 15194 Baseline — No Verified Full-System UL 2849 (CE / EN 15194 (No verified UL 2849 NRTL cert for NYC)) | Yes | 250W / Class 2 (15.5 mph) | 250W / 25 km/h | full_20 |
| [Engwe EP-2 Pro](https://ebike-legal.web-tools-box.com/bike/engwe-ep-2-pro/) | No Full-System UL 2849 (FAILS NYC LL39 & CA SB 1271) (None Verified (Generic CE/BMS claims only — NOT UL 2849 listed)) | No | 750W / Class 2 / Unlocked 28 mph | 250W / 25 km/h | full_28 |
| [Engwe Engine Pro 2.0](https://ebike-legal.web-tools-box.com/bike/engwe-engine-pro-2/) | No Verified Full-System UL 2849 (Standard 2.0 Edition) (CE / EN 15194 Claimed (EU 250W); Lacks public full-system UL 2849 NRTL cert) | Yes | 750W / Class 2 / Unlocked 28 mph | 250W / 25 km/h | full_28 |
| [Engwe L20](https://ebike-legal.web-tools-box.com/bike/engwe-l20/) | No Full-System UL 2849 on Base L20 (Only L20 3.0 Pursued UL) (CE / EN 15194 (EU 250W); Base L20 lacks verified UL 2849 NRTL listing) | Yes | 750W / Class 2 / Unlocked 28 mph | 250W / 25 km/h | full_20 |
| [Engwe Mapfour N1 Pro](https://ebike-legal.web-tools-box.com/bike/engwe-mapfour-n1-pro/) | EN 15194 Certified (EU/UK Street-Legal) — No UL 2849 (EN 15194 / CE Accredited Lab (EU-focused; no NYC UL 2849 cert)) | Yes | 250W / Class 1 (EU Import) | 250W / 25 km/h | none |
| [Engwe Mapfour N1 Air](https://ebike-legal.web-tools-box.com/bike/engwe-mapfour-n1-air/) | EN 15194 Certified (EU/UK Street-Legal) — No UL 2849 (EN 15194 / CE Accredited Lab (EU-focused; no NYC UL 2849 cert)) | Yes | 250W / Class 1 (EU Import) | 250W / 25 km/h | none |
| [Engwe M20](https://ebike-legal.web-tools-box.com/bike/engwe-m20/) | No Full-System UL 2849 on Base M20 (Only M20 3.0 Added TÜV UL) (None Verified on Standard M20 (Verify TÜV UL 2849 only on newer M20 3.0)) | No | 750W / Class 2 / Unlocked 28 mph | 250W / 25 km/h | full_28 |
| [Lectric XP 3.0](https://ebike-legal.web-tools-box.com/bike/lectric-xp-3-0/) | Verified Full-System UL 2849 + UL 2271 (SGS NRTL) (SGS North America (OSHA NRTL)) | No | 500W / Class 2 (User-Adjustable to Class 3) | 500W / 45 km/h | full_20 |
| [Lectric XPeak](https://ebike-legal.web-tools-box.com/bike/lectric-xpeak/) | Verified Full-System UL 2849 + UL 2271 (SGS NRTL) (SGS North America (OSHA NRTL)) | No | 750W / Class 2 (Adjustable to Class 3) | 750W / 45 km/h | full_20 |
| [Lectric ONE](https://ebike-legal.web-tools-box.com/bike/lectric-one/) | Verified Full-System UL 2849 + UL 2271 (SGS NRTL) (SGS North America (OSHA NRTL)) | No | 750W / Class 2 (Adjustable to Class 3) | 750W / 45 km/h | full_20 |
| [Himiway D5 (Zebra)](https://ebike-legal.web-tools-box.com/bike/himiway-d5-zebra/) | UL 2849 + UL 2271 on D5 2.0 (Verify Revision vs Legacy Zebra!) (UL 2849 + UL 2271 Listed on D5 2.0 Series (Legacy Zebra = Samsung cells/UL 2271 only)) | Yes | 750W / Class 2 (Adjustable to Class 3) | 250W / 25 km/h | full_20 |
| [Himiway C5](https://ebike-legal.web-tools-box.com/bike/himiway-c5/) | Battery UL 2271 — Full UL 2849 Not on Official Himiway List (Verify!) (Samsung Cells / UL 2271 Claims (Official Himiway UL 2849 list names A7 & D5 2.0, NOT C5)) | No | 750W / Class 2 (Unlockable Off-Road) | 250W / 25 km/h | full_20 |
| [ADO Air 20](https://ebike-legal.web-tools-box.com/bike/ado-air-20/) | SGS EN 15194 / UKCA Certified (EU/UK/AU/CA) — No UL 2849 (SGS Accredited Lab (DIN EN 15194:2017, CE, UKCA, UN38.3 — No NYC UL 2849)) | Yes | 350W / Class 2 (International Spec) | 250W / 25 km/h | full_20 |
| [ADO Air 28](https://ebike-legal.web-tools-box.com/bike/ado-air-28/) | SGS EN 15194 / UKCA Certified (EU/UK/AU/CA) — No UL 2849 (SGS Accredited Lab (DIN EN 15194:2017, CE, UKCA, UN38.3 — No NYC UL 2849)) | Yes | 250W / Class 2 (International Spec) | 250W / 25 km/h | full_20 |
| [Ouxi V8 (C80 Fatbike)](https://ebike-legal.web-tools-box.com/bike/ouxi-v8/) | No US UL 2849 (FAILS NYC LL39 & CA SB 1271) — ILT / Rollerbank Scrutiny in NL (None Verified for UL 2849 (EU locked 250W batches rely on CE only; older/unlocked batches failed NL ILT inspections)) | No | 750W / Off-Road / Unlocked 28+ mph | 250W / 25 km/h | full_28 |
| [Ouxi V20 Fatbike](https://ebike-legal.web-tools-box.com/bike/ouxi-v20/) | No US UL 2849 — High NL/BE/DE Police Rollerbank & Throttle Risk (None Verified for UL 2849 (CE self-declaration only; frequent grey-market 750W/unlocked batches in NL & BE)) | No | 750W / Off-Road / Unlocked 28+ mph | 250W / 25 km/h | full_28 |
| [Rad Power RadRunner 3 Plus](https://ebike-legal.web-tools-box.com/bike/rad-power-radrunner-3-plus/) | Verified Full-System UL 2849 + UL 2271 SafeShield Battery (US) (UL 2849 & UL 2271 Certified (SafeShield thermal-barrier potted battery pack; US-only after EU exit)) | No | 750W / Class 2 (Switchable to Class 1) | 750W / 32 km/h | full_20 |
| [Rad Power RadExpand 5 Plus](https://ebike-legal.web-tools-box.com/bike/rad-power-radexpand-5-plus/) | Verified Full-System UL 2849 + UL 2271 SafeShield Battery (US) (UL 2849 & UL 2271 Certified (SafeShield thermal-barrier battery; North America only after EU exit)) | No | 750W / Class 2 (Switchable to Class 1) | 750W / 32 km/h | full_20 |
| [QMWheel V20 Pro](https://ebike-legal.web-tools-box.com/bike/qmwheel-v20-pro/) | No US UL 2849 — 250W Sticker on 750W-Capable Hardware (RTL Nieuws 2024) (None Verified (CE self-declaration only; no NRTL UL 2849 listing and no published EN 15194 test report)) | No | 750W / Not officially sold in the US (grey-import 750W / 28 mph) | 250W / 25 km/h | full_28 |
| [Knaap AMS](https://ebike-legal.web-tools-box.com/bike/knaap-ams/) | EU EPAC Spec (250W / 25 km/h / No Throttle) — No US UL 2849 (Dutch-brand CE / EN 15194 EPAC declaration (Amsterdam); no NRTL UL 2849 listing — not sold in the US) | Yes | 250W / Not sold in the US (EU 250W EPAC spec) | 250W / 25 km/h | none |
| [Phatfour FLB+ (FLS+)](https://ebike-legal.web-tools-box.com/bike/phatfour-flb-plus/) | 100% EU EN 15194 Legal (250W / 25 km/h / No Throttle) — No US UL 2849 (Dutch Manufacturer CE / EN 15194 EPAC Compliance (No US NRTL UL 2849 — Europe only)) | Yes | 250W / Not sold in the US (Dutch/EU 250W EPAC model) | 250W / 25 km/h | none |
| [Brekr F250](https://ebike-legal.web-tools-box.com/bike/brekr-f250/) | 100% EU EN 15194 Legal (250W / 25 km/h / Gates Belt) — No US UL 2849 (Dutch Manufacturer CE / EN 15194 EPAC Compliance (No US NRTL UL 2849 — Europe only)) | Yes | 250W / Not sold in the US (Dutch/EU 250W EPAC model) | 250W / 25 km/h | none |

## Disclaimer & License

Compliance and insurance data are compiled from published manufacturer specifications, NRTL/ART/Sold Secure certification directories, and insurer policy booklets for informational purposes only — not legal or insurance advice. Always confirm local ordinances and your exact policy schedule.

MIT License. Last synced: `2026-12-22`.
