---
shortcode: hollotheclericoftempestor
name: {full: Hollo the Cleric of Tempestor}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [cleric, warrior]
  gender: male
  species: humanflk
  age: 42
  height: 5' 5"
  weight: 155 lbs
  frame: heavy
  appearance:
    eye_color: blue
    hair_color: brown
    skin_color: fair
    complexion: [clear]
    extra_features: [one eye missing]
  packFolder: extrasclergy
  occupation: Cleric/Tempestor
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 91}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 40}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 27}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 52}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 44}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 98}}
    - {shortcode: language, type: skill, name: Language(Common), system: {masteryLevel: 89}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 44}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 78}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 56}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 48}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 83}}
    - shortcode: script
      type: skill
      name: Script(Runic)
      system: {shortcode: scriptrunic, masteryLevel: 83}
    - {shortcode: axe, type: skill, system: {masteryLevel: 112}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 48}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 63}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 56}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 72}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 39}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 52}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 60}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 36}}
    - {shortcode: law, type: skill, system: {masteryLevel: 26}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 28}}
    - {shortcode: runecraft, type: skill, system: {masteryLevel: 56}}
    - {shortcode: seamanship, type: skill, system: {masteryLevel: 26}}
    - {shortcode: tempestor, type: skill, system: {masteryLevel: 105}}
    - {shortcode: pence, type: miscgear, system: {quantity: 670}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - name: Holy Symbol, brass
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 12, weight: 0.1}
    - name: Ring, Copper
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 1, weight: 0.03}
    - name: Holy Symbol, wood
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 8, weight: 0.1}
  system:
    species: human
    move: {base: 6}
    abilities:
      strength: {base: 18}
      stamina: {base: 11}
      dexterity: {base: 13}
      agility: {base: 6}
      intelligence: {base: 16}
      aura: {base: 12}
      will: {base: 11}
      eyesight: {base: 10}
      hearing: {base: 12}
      smell: {base: 12}
      voice: {base: 13}
      comeliness: {base: 11}
      morality: {base: 16}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 63}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 98}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 27}}
    - {model: commons-sohl-skill-srvl}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 89}}
    - {model: commons-sohl-skill-script, name: Script(Runic), system: {masteryLevelBase: 83}}
    - model: commons-sohl-skill-script
      name: Script(Common)
      system: {shortcode: scriptcommon, masteryLevelBase: 83}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-mysticalability-runecft, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-smsh, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 670}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-kni}
    - {model: commons-sohl-miscgear-holysymbrass}
    - {model: commons-sohl-miscgear-ringcopper}
    - {model: commons-sohl-miscgear-holysymwood}
    - {name: Tempestor, type: affiliation, system: {shortcode: tempestor, subType: divine}}
    - name: Tempestor
      type: skill
      system:
        subType: mystical
        shortcode: tempestor
        skillBaseFormula: sb(attr.wil, attr.rea)
        masteryLevelBase: 105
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

**Height**: 5' 5"
**Frame**: Heavy
**Weight**: 155
**Size**: 6
**Comeliness**: Average
**Complexion**: Fair
**Hair Color**: Brown
**Eye Color**: Blue
**Voice**: Pleasant

# Dossier {#dossier}

**Age**: 42
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: Eldest of 5
**Siblings**: MFMMM
**Parentage**: Offspring
**Offspring**: Both parents alive and living together
**Estrangement**: Popular
**Clanhead**: Father/Mother
**Medical**: One Eye Missing/Blind

## Notes

Modifier to AttributesAGL of -1 (from 8) {Frame=Heavy}

Eldest gets +5 on estrangement roll.

Modifier to HairColor of +25 (from 21) {Complexion=Fair, Species=Human}

Modifier to EyeColor of -10 (from 37) {Complexion=Fair, Species=Human}

One Eye Missing/Blind mod to Eyssight: -3

Heavy frame resulted in -1 agility mod.

Modifier to StartingEquipment of +200 (from 71) {SocialClass=Unguilded}
