---
shortcode: brylwetheherald
name: {full: Brylwe the Herald}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [courtier, warrior]
  gender: male
  species: humanflk
  age: 58
  height: 5' 8"
  weight: 122 lbs
  frame: scant
  appearance:
    eye_color: blue
    hair_color: brown
    skin_color: swarthy
    complexion: [clear]
    extra_features: [one arm deformed]
  packFolder: extrasnobles
  occupation: Herald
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 60}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 91}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 56}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 72}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 52}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 36}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 48}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 84}}
    - {shortcode: language, type: skill, name: Language(Common), system: {masteryLevel: 64}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 55}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 98}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 44}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 92}}
    - {shortcode: axe, type: skill, name: Handaxe (Axe), system: {masteryLevel: 60}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 77}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 90}}
    - {shortcode: polearm, type: skill, name: Lance (Polearm), system: {masteryLevel: 54}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 105}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 66}}
    - {shortcode: sword, type: skill, name: Broadsword (Sword), system: {masteryLevel: 60}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 72}}
    - {shortcode: drawing, type: skill, system: {masteryLevel: 72}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 48}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 84}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 33}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 72}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 26}}
    - {shortcode: pence, type: miscgear, system: {quantity: 3633}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: SgClk, type: armorgear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: Dgr, type: weapongear}
    - {shortcode: Kni, type: weapongear}
    - {shortcode: backbagsmcanvas, type: containergear}
    - {shortcode: tndrbx, type: miscgear}
    - {shortcode: LtCap, type: armorgear}
    - {shortcode: writingkitportable, type: miscgear}
    - {shortcode: spoonwooden, type: miscgear}
  system:
    species: human
    move: {base: 16}
    abilities:
      strength: {base: 7}
      stamina: {base: 18}
      dexterity: {base: 14}
      agility: {base: 15}
      intelligence: {base: 15}
      aura: {base: 13}
      will: {base: 16}
      eyesight: {base: 6}
      hearing: {base: 9}
      smell: {base: 9}
      voice: {base: 13}
      comeliness: {base: 5}
      morality: {base: 8}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 5}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 13}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 56}}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-folklr}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 63}}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 105}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 72}}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 64}}
    - {model: commons-sohl-skill-script, name: Script(Common), system: {masteryLevelBase: 92}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 26}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 3633}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-ltcboot}
    - {model: commons-sohl-armorgear-sgclk}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-dgr}
    - {model: commons-sohl-weapongear-kni}
    - {model: commons-sohl-containergear-bgsmcvs}
    - {model: commons-sohl-miscgear-tndrbx}
    - {model: commons-sohl-armorgear-ltcap}
    - {model: commons-sohl-miscgear-scribekit}
    - {model: commons-sohl-miscgear-spoonpewte}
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
**Comeliness**: Ugly
**Complexion**: Swarthy
**Hair Color**: Brown
**Eye Color**: Blue
**Voice**: Pleasant

# Dossier {#dossier}

**Age**: 58
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: 3rd child of 8
**Siblings**: FMMfFMFF
**Parentage**: Fostered
**Estrangement**: Popular
**Clanhead**: Father's Father/Mother
**Medical**: Deformed/Missing Arm

## Notes

Modifier to AttributesAGL of +2 (from 11) {Frame=Scant}

Modifier to EyeColor of +15 (from 11) {Complexion=Swarthy, Species=Human}

Deformed/Missing Arm mod to Dexterity: -2

122lbs weight resulted in -2 strength mod.

Scant frame resulted in +2 agility mod.

Modifier to StartingEquipment of +200 (from 87) {SocialClass=Unguilded}
