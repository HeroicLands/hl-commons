---
shortcode: serele
name: {full: Serele}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [cleric, infiltrator]
  gender: female
  species: humanflk
  age: 31
  height: 5' 8"
  weight: 122 lbs
  frame: scant
  appearance:
    eye_color: gray
    hair_color: auburn
    skin_color: medium
    complexion: [clear]
    extra_features: [Scars]
  packFolder: extrasclergy
  occupation: Cleric/Noctis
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
    - {shortcode: acrobatics, type: skill, system: {masteryLevel: 40}}
    - {shortcode: climbing, type: skill, system: {masteryLevel: 50}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 55}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 40}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 60}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 70}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 40}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 50}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 75}}
    - {shortcode: language, type: skill, name: Language(Common), system: {masteryLevel: 75}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 60}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 52}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 64}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 44}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 82}}
    - shortcode: script
      type: skill
      name: Script(Elvish)
      system: {shortcode: scriptelvish, masteryLevel: 82}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 60}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 112}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 70}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 30}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 18}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 42}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 26}}
    - {shortcode: law, type: skill, system: {masteryLevel: 32}}
    - {shortcode: lockcraft, type: skill, system: {masteryLevel: 52}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 33}}
    - {shortcode: noctis, type: skill, system: {masteryLevel: 80}}
    - {shortcode: pence, type: miscgear, system: {quantity: 732}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - name: Holy Symbol, brass
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 12, weight: 0.1}
    - name: Lockpick kit
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 24, weight: 1}
  system:
    species: human
    move: {base: 13}
    abilities:
      strength: {base: 6}
      stamina: {base: 11}
      dexterity: {base: 11}
      agility: {base: 13}
      intelligence: {base: 14}
      aura: {base: 10}
      will: {base: 18}
      eyesight: {base: 10}
      hearing: {base: 7}
      smell: {base: 7}
      voice: {base: 14}
      comeliness: {base: 10}
      morality: {base: 4}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 4}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 14}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 112}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-srvl}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-acro, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-lgdm, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 75}}
    - {model: commons-sohl-skill-script, name: Script(Elvish), system: {masteryLevelBase: 82}}
    - model: commons-sohl-skill-script
      name: Script(Common)
      system: {shortcode: scriptcommon, masteryLevelBase: 82}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 18}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-law, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-lock, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 732}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-kni}
    - {model: commons-sohl-miscgear-holysymbrass}
    - {model: commons-sohl-miscgear-lkpickkit}
    - {name: Noctis, type: affiliation, system: {shortcode: noctis, subType: divine}}
    - name: Noctis
      type: skill
      system:
        subType: mystical
        shortcode: noctis
        skillBaseFormula: sb(attr.wil, attr.rea)
        masteryLevelBase: 80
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

**Height**: 5' 8"
**Frame**: Scant
**Weight**: 122
**Size**: 5
**Comeliness**: Average
**Complexion**: Medium
**Hair Color**: Auburn
**Eye Color**: Gray
**Voice**: Pleasant

# Dossier {#dossier}

**Age**: 31
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: Eldest of 8
**Siblings**: FfFFMfFf
**Parentage**: Offspring
**Offspring**: Mother dead
**Estrangement**: Favorite
**Clanhead**: Great Grandfather's Aunt/Uncle
**Medical**: Scars

## Notes

Modifier to Frame of -3 (from 8) {Sex=Female, Species=Human}

Modifier to AttributesAGL of +2 (from 9) {Frame=Scant}

Modifier to AttributesAUR of +2 (from 8) {Sex=Female, Species=Human}

Eldest gets +5 on estrangement roll.

Scars mod to Comeliness: -2

122lbs weight resulted in -2 strength mod.

Scant frame resulted in +2 agility mod.

Modifier to StartingEquipment of +200 (from 72) {SocialClass=Unguilded}
