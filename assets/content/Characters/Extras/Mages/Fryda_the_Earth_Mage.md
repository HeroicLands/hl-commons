---
shortcode: frydatheearthmage
name: {full: Fryda the Earth Mage}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [mage, artisan]
  gender: female
  species: humanflk
  age: 42
  height: 5' 4"
  weight: 137 lbs
  frame: medium
  appearance:
    eye_color: brown
    hair_color: blonde
    skin_color: swarthy
    complexion: [clear]
    extra_features: []
  packFolder: extrasmages
  occupation: Mage/Earth****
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 50}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 60}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 40}}
    - {shortcode: legerdemain, type: skill, system: {masteryLevel: 39}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 60}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 70}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 52}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 42}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 61}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 50}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 44}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 32}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 109}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 55}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 40}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 55}}
    - {shortcode: glassworking, type: skill, system: {masteryLevel: 52}}
    - {shortcode: jewelcraft, type: skill, system: {masteryLevel: 52}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 42}}
    - {shortcode: metal, type: skill, system: {masteryLevel: 42}}
    - {shortcode: earth, type: skill, system: {masteryLevel: 105}}
    - {shortcode: aether, type: skill, system: {masteryLevel: 90}}
    - {shortcode: water, type: skill, system: {masteryLevel: 39}}
    - {shortcode: psyche, type: skill, system: {masteryLevel: 80}}
    - {shortcode: pence, type: miscgear, system: {quantity: 2926}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: SgClk, type: armorgear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - name: Unknown Magic Item
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
    - {shortcode: beltpouchl3, type: containergear}
    - name: Notebook
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 50, weight: 2}
    - name: Ring, Copper
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 1, weight: 0.03}
    - {shortcode: spoonwooden, type: miscgear}
    - {shortcode: tankardwooden, type: miscgear}
    - {shortcode: waterskinsm, type: miscgear}
    - name: Unknown/broken magical item
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
  system:
    species: human
    move: {base: 11}
    abilities:
      strength: {base: 11}
      stamina: {base: 7}
      dexterity: {base: 13}
      agility: {base: 7}
      intelligence: {base: 14}
      aura: {base: 16}
      will: {base: 14}
      eyesight: {base: 13}
      hearing: {base: 11}
      smell: {base: 12}
      voice: {base: 7}
      comeliness: {base: 10}
      morality: {base: 6}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 7}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-melee}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-srvl}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lgdm, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-script, name: Script(Common), system: {masteryLevelBase: 109}}
    - {model: commons-sohl-skill-glas, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-jewl, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 2926}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-ltcboot}
    - {model: commons-sohl-armorgear-sgclk}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-kni}
    - {name: Unknown Magic Item, type: miscgear, system: {value: 0, weight: 1}}
    - {model: commons-sohl-containergear-beltpouchl3}
    - {model: commons-sohl-miscgear-booktrvl}
    - {model: commons-sohl-miscgear-ringcopper}
    - {model: commons-sohl-miscgear-spoonpewte}
    - {model: commons-sohl-miscgear-tankardpew}
    - {model: commons-sohl-containergear-wtrskin}
    - {name: Unknown/broken magical item, type: miscgear, system: {value: 0, weight: 1}}
    - {name: Metal, type: affiliation, system: {shortcode: metal, subType: arcane}}
    - {name: Earth, type: affiliation, system: {shortcode: earth, subType: arcane}}
    - {name: Aether, type: affiliation, system: {shortcode: aether, subType: arcane}}
    - {name: Water, type: affiliation, system: {shortcode: water, subType: arcane}}
    - {name: Psyche, type: affiliation, system: {shortcode: psyche, subType: arcane}}
    - name: Metal
      type: skill
      system:
        subType: mystical
        shortcode: metal
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 42
    - name: Earth
      type: skill
      system:
        subType: mystical
        shortcode: earth
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 105
    - name: Aether
      type: skill
      system:
        subType: mystical
        shortcode: aether
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 90
    - name: Water
      type: skill
      system:
        subType: mystical
        shortcode: water
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 39
    - name: Psyche
      type: skill
      system:
        subType: mystical
        shortcode: psyche
        skillBaseFormula: sb(attr.aur, attr.rea)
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

**Height**: 5' 4"
**Frame**: Medium
**Weight**: 137
**Size**: 6
**Comeliness**: Average
**Complexion**: Swarthy
**Hair Color**: Blond
**Eye Color**: Brown
**Voice**: Unpleasant

# Dossier {#dossier}

**Age**: 42
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: 5th child of 5
**Siblings**: MFFmF
**Parentage**: Bastard
**Estrangement**: Unpopular
**Clanhead**: Aunt/Uncle
**Medical**: *Parasites

## Notes

Modifier to Frame of -3 (from 12) {Sex=Female, Species=Human}

Modifier to AttributesAUR of +2 (from 14) {Sex=Female, Species=Human}

Modifier to EyeColor of +15 (from 69) {Complexion=Swarthy, Species=Human}

Parastites cause special penalty to Rhetoric and Lovecraft until cured.

137lbs weight resulted in -1 strength mod.

Modifier to StartingEquipment of +200 (from 26) {SocialClass=Unguilded}
