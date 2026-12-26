---
shortcode: piristhelexicographer
name: {full: Piris the Lexicographer}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [artisan, scholar]
  gender: female
  species: humanflk
  age: 28
  height: 5' 1"
  weight: 161 lbs
  frame: scant
  appearance:
    eye_color: blue
    hair_color: auburn
    skin_color: fair
    complexion: [clear]
    extra_features: [obese]
  packFolder: extrasguilded
  occupation: Lexicographer
hm3:
  type: character
  items:
    - {shortcode: skull, type: armorlocation}
    - {shortcode: face, type: armorlocation}
    - {shortcode: neck, type: armorlocation}
    - {shortcode: lshoulder, type: armorlocation}
    - {shortcode: rshoulder, type: armorlocation}
    - {shortcode: luparm, type: armorlocation}
    - {shortcode: ruparm, type: armorlocation}
    - {shortcode: lelb, type: armorlocation}
    - {shortcode: relb, type: armorlocation}
    - {shortcode: lhand, type: armorlocation}
    - {shortcode: rhand, type: armorlocation}
    - {shortcode: thorax, type: armorlocation}
    - {shortcode: abdm, type: armorlocation}
    - {shortcode: groin, type: armorlocation}
    - {shortcode: lhip, type: armorlocation}
    - {shortcode: rhip, type: armorlocation}
    - {shortcode: lthigh, type: armorlocation}
    - {shortcode: rthigh, type: armorlocation}
    - {shortcode: lknee, type: armorlocation}
    - {shortcode: rknee, type: armorlocation}
    - {shortcode: lcalf, type: armorlocation}
    - {shortcode: rcalf, type: armorlocation}
    - {shortcode: lfoot, type: armorlocation}
    - {shortcode: rfoot, type: armorlocation}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 48}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 45}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 55}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 55}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 44}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 33}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 59}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 18}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 27}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 32}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 109}}
    - shortcode: script
      type: skill
      name: Script(Runic)
      system: {shortcode: scriptrunic, masteryLevel: 83}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 60}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 84}}
    - {shortcode: inkcraft, type: skill, system: {masteryLevel: 91}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 39}}
    - shortcode: hidework
      type: skill
      name: Parchment and Vellum (Hidework)
      system: {masteryLevel: 91}
    - {shortcode: pence, type: miscgear, system: {quantity: 679}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: SgClk, type: armorgear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - {shortcode: tndrbx, type: miscgear}
    - {shortcode: papercasel, type: miscgear}
    - {shortcode: writingkitportable, type: miscgear}
    - {shortcode: tankardwooden, type: miscgear}
    - name: Vellum, 10 sheets
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 20, weight: 0.1}
    - {shortcode: waterskinsm, type: miscgear}
    - name: Comb, wood
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 2, weight: 0.1}
  system:
    species: human
    move: {base: 10}
    abilities:
      strength: {base: 7}
      stamina: {base: 10}
      dexterity: {base: 17}
      agility: {base: 14}
      intelligence: {base: 12}
      aura: {base: 10}
      will: {base: 11}
      eyesight: {base: 11}
      hearing: {base: 11}
      smell: {base: 13}
      voice: {base: 6}
      comeliness: {base: 10}
      morality: {base: 12}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 17}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 6}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-folklr}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-melee}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-srvl}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 59}}
    - {model: commons-sohl-skill-script, name: Script(Runic), system: {masteryLevelBase: 83}}
    - model: commons-sohl-skill-script
      name: Script(Common)
      system: {shortcode: scriptcommon, masteryLevelBase: 109}
    - model: commons-sohl-skill-hide
      name: Parchment and Vellum (Hidework)
      system: {masteryLevelBase: 91}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 679}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-ltcboot}
    - {model: commons-sohl-armorgear-sgclk}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-kni}
    - {model: commons-sohl-miscgear-tndrbx}
    - {model: commons-sohl-containergear-papercasel}
    - {model: commons-sohl-miscgear-scribekit}
    - {model: commons-sohl-miscgear-tankardpew}
    - {model: commons-sohl-miscgear-vellumperp, system: {quantity: 10}}
    - {model: commons-sohl-containergear-wtrskin}
    - {model: commons-sohl-miscgear-groomkitcom}
  system:
    body:
      structure:
        zones:
          - {name: Head, shortcode: headzone, probWeight: 1}
          - {name: Arms, shortcode: armszone, probWeight: 4}
          - {name: Torso, shortcode: torsozone, probWeight: 4}
          - {name: Legs, shortcode: legszone, probWeight: 6}
        parts:
          - name: Head
            shortcode: headpart
            bodyZoneCode: headzone
            roles: [vital]
            canHoldItem: false
            probWeight: 1
          - name: Right Arm
            shortcode: rarmpart
            bodyZoneCode: armszone
            roles: [manipulator]
            canHoldItem: true
            probWeight: 2
          - name: Left Arm
            shortcode: larmpart
            bodyZoneCode: armszone
            roles: [manipulator]
            canHoldItem: true
            probWeight: 2
          - name: Torso
            shortcode: torsopart
            bodyZoneCode: torsozone
            roles: [core]
            canHoldItem: false
            probWeight: 4
          - name: Right Leg
            shortcode: rlegpart
            bodyZoneCode: legszone
            roles: [locomotor]
            canHoldItem: false
            probWeight: 3
          - name: Left Leg
            shortcode: llegpart
            bodyZoneCode: legszone
            roles: [locomotor]
            canHoldItem: false
            probWeight: 3
        locations:
          - name: Skull
            shortcode: skullloc
            bodyPartCode: headpart
            bleedingSusceptibility: low
            amputability: none
            shockValue: 5
            probWeight: 500
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Eye
            shortcode: leyeloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Eye
            shortcode: reyeloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Nose
            shortcode: noseloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 5
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Cheek
            shortcode: lcheekloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Cheek
            shortcode: rcheekloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Ear
            shortcode: learloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Ear
            shortcode: rearloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 15
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Mouth
            shortcode: mouthloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Jaw
            shortcode: jawloc
            bodyPartCode: headpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 60
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Neck
            shortcode: neckloc
            bodyPartCode: headpart
            bleedingSusceptibility: high
            amputability: low
            shockValue: 5
            probWeight: 200
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Shoulder
            shortcode: rshldloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Upper Arm
            shortcode: rupaloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Elbow
            shortcode: relbloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Forearm
            shortcode: rfraloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Hand
            shortcode: rhandloc
            bodyPartCode: rarmpart
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Shoulder
            shortcode: lshldloc
            bodyPartCode: larmpart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 3
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Upper Arm
            shortcode: lupaloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Elbow
            shortcode: lelbloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Forearm
            shortcode: lfraloc
            bodyPartCode: larmpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Hand
            shortcode: lhandloc
            bodyPartCode: larmpart
            bleedingSusceptibility: none
            amputability: high
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Thorax
            shortcode: thrxloc
            bodyPartCode: torsopart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Abdomen
            shortcode: abdmnloc
            bodyPartCode: torsopart
            bleedingSusceptibility: high
            amputability: none
            shockValue: 4
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Pelvis
            shortcode: plvisloc
            bodyPartCode: torsopart
            bleedingSusceptibility: medium
            amputability: none
            shockValue: 4
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Thigh
            shortcode: rthghloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Knee
            shortcode: rkneeloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Calf
            shortcode: rcalfloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Right Foot
            shortcode: rfootloc
            bodyPartCode: rlegpart
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Thigh
            shortcode: lthghloc
            bodyPartCode: llegpart
            bleedingSusceptibility: medium
            amputability: low
            shockValue: 3
            probWeight: 40
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Knee
            shortcode: lkneeloc
            bodyPartCode: llegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 2
            probWeight: 10
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Calf
            shortcode: lcalfloc
            bodyPartCode: llegpart
            bleedingSusceptibility: low
            amputability: medium
            shockValue: 1
            probWeight: 30
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
          - name: Left Foot
            shortcode: lfootloc
            bodyPartCode: llegpart
            bleedingSusceptibility: none
            amputability: medium
            shockValue: 2
            probWeight: 20
            protectionBase: {blunt: 0, edged: 0, piercing: 0, fire: 0}
      weight: {base: null, calc: (9 * str) + 50}
      reachBase: 0
      bodyScaleBase: 1
      personalFatigue: enc + 5
    currentMoveMedium: terrestrial
    movementProfiles:
      - medium: terrestrial
        feetPerRound: 50
        leaguesPerWatch: 5
        encumbrance: floor(wt/4)
        strMod: -5 * floor((str - 10) / 2)
        disabled: false
---

# Appearance {#appearance}

**Height**: 5' 1"
**Frame**: Scant
**Weight**: 161
**Size**: 6
**Comeliness**: Average
**Complexion**: Fair
**Hair Color**: Auburn
**Eye Color**: Blue
**Voice**: Unpleasant

# Dossier {#dossier}

**Age**: 28
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: 2nd child of 10
**Siblings**: FFfMfMmfMM
**Parentage**: Orphan
**Estrangement**: Popular
**Clanhead**: Aunt/Uncle
**Medical**: Obesity

## Notes

Modifier to Frame of -3 (from 6) {Sex=Female, Species=Human}

Modifier to AttributesAGL of +2 (from 13) {Frame=Scant}

Modifier to AttributesAUR of +2 (from 8) {Sex=Female, Species=Human}

Modifier to HairColor of +25 (from 37) {Complexion=Fair, Species=Human}

Modifier to EyeColor of -10 (from 25) {Complexion=Fair, Species=Human}

Obesity mod to Agility: -3

101lbs weight resulted in -3 strength mod.

Scant frame resulted in +2 agility mod.

Modifier to StartingEquipment of +200 (from 52) {SocialClass=Unguilded}
