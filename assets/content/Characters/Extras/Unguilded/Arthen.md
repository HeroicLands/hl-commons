---
shortcode: arthen
name: {full: Arthen}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [warrior]
  gender: female
  species: elfflk
  age: 222
  height: 5' 2"
  weight: 143 lbs
  frame: heavy
  appearance:
    eye_color: gray
    hair_color: blonde
    skin_color: pale
    complexion: [clear]
    extra_features: []
  packFolder: extrasunguilded
  occupation: Elf Guardian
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 40}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 84}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 36}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 44}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 48}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 70}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 52}}
    - {shortcode: language, type: skill, name: "Language(Elvish)", system: {masteryLevel: 62}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 18}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 36}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 33}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 84}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 55}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 99}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 70}}
    - {shortcode: sword, type: skill, name: Longknife (Sword), system: {masteryLevel: 60}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 48}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 40}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 26}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 33}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 40}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 33}}
    - {shortcode: pence, type: miscgear, system: {quantity: 5175}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: RClk, type: armorgear}
    - {shortcode: SgClk, type: armorgear}
    - {shortcode: CHood, type: armorgear}
    - {shortcode: SHaub, type: armorgear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: Dgr, type: weapongear}
    - name: Anklet, Silver
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 120, weight: 0.125}
    - {shortcode: backbagsmcanvas, type: containergear}
    - {shortcode: LtLeg, type: armorgear}
    - {shortcode: RndSh, type: weapongear}
    - {shortcode: tankardwooden, type: miscgear}
  system:
    species: elf
    move: {base: 6}
    abilities:
      strength: {base: 11}
      stamina: {base: 16}
      dexterity: {base: 8}
      agility: {base: 5}
      intelligence: {base: 11}
      aura: {base: 15}
      will: {base: 15}
      eyesight: {base: 16}
      hearing: {base: 13}
      smell: {base: 13}
      voice: {base: 11}
      comeliness: {base: 7}
      morality: {base: 19}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 11}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 70}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 78}}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language(Elvish)", system: {masteryLevelBase: 62}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 5175}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-ltcboot}
    - {model: commons-sohl-armorgear-rclk}
    - {model: commons-sohl-armorgear-sgclk}
    - {model: commons-sohl-armorgear-chood}
    - {model: commons-sohl-armorgear-shaub}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-dgr}
    - {model: commons-sohl-miscgear-ankletsilver}
    - {model: commons-sohl-containergear-bgsmcvs}
    - {model: commons-sohl-armorgear-lttrsr}
    - {model: commons-sohl-weapongear-rndsh}
    - {model: commons-sohl-miscgear-tankardpew}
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

**Height**: 5' 2"
**Frame**: Heavy
**Weight**: 143
**Size**: 6
**Comeliness**: Plain
**Complexion**: Pale
**Hair Color**: Blond
**Eye Color**: Gray
**Voice**: Average

# Dossier {#dossier}

**Age**: 222
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: 3rd child of 3
**Siblings**: mfF
**Parentage**: Fostered
**Estrangement**: Unpopular
**Clanhead**: Aunt/Uncle

## Notes

Modifier to Frame of -2 (from 16) {Species=Elf}

Modifier to AttributesSTR of +1 (from 11) {Species=Elf}

Modifier to AttributesSTA of +1 (from 15) {Species=Elf}

Modifier to AttributesDEX of +2 (from 6) {Species=Elf}

Modifier to AttributesAGL of +2 (from 4) {Species=Elf}

Modifier to AttributesEYE of +2 (from 14) {Species=Elf}

Modifier to AttributesHGR of +2 (from 11) {Species=Elf}

Modifier to AttributesSML of +3 (from 10) {Species=Elf}

Modifier to AttributesVOI of +2 (from 9) {Species=Elf}

Modifier to AttributesCOM of +1 (from 6) {Species=Elf}

Modifier to AttributesAUR of +4 (from 11) {Species=Elf}

Modifier to AttributesMOR of +3 (from 16) {Species=Elf}

Modifier to SiblingRank of -20 (from 77) {Species=Elf}

143lbs weight resulted in -1 strength mod.

Heavy frame resulted in -1 agility mod.

Modifier to StartingEquipment of +200 (from 59) {SocialClass=Unguilded}
