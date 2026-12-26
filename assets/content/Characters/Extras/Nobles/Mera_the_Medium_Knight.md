---
shortcode: merathemediumknight
name: {full: Mera the Medium Knight}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [warrior, courtier]
  gender: female
  species: humanflk
  age: 49
  height: 5' 3"
  weight: 208 lbs
  frame: light
  appearance:
    eye_color: amber
    hair_color: brown
    skin_color: medium
    complexion: [clear]
    extra_features: []
  packFolder: extrasnobles
  occupation: Feudal Knight, Medium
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 98}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 24}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 36}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 36}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 55}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 36}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 65}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 80}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 27}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 30}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 40}}
    - {shortcode: axe, type: skill, name: Handaxe (Axe), system: {masteryLevel: 108}}
    - {shortcode: dagger, type: skill, system: {masteryLevel: 66}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 90}}
    - {shortcode: polearm, type: skill, name: Lance (Polearm), system: {masteryLevel: 108}}
    - {shortcode: riding, type: skill, system: {masteryLevel: 66}}
    - {shortcode: shield, type: skill, system: {masteryLevel: 108}}
    - {shortcode: sword, type: skill, name: Broadsword (Sword), system: {masteryLevel: 99}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 72}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 72}}
    - {shortcode: heraldry, type: skill, system: {masteryLevel: 22}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 33}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 52}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 24}}
    - {shortcode: pence, type: miscgear, system: {quantity: 6434}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: PlGtHlm, type: armorgear}
    - {shortcode: SgLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: SgTunic, type: armorgear}
    - {shortcode: HAxe, type: weapongear}
    - {shortcode: Kni, type: weapongear}
    - name: Anklet, Copper
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 5, weight: 0.125}
    - {shortcode: backbagsmcanvas, type: containergear}
    - {shortcode: tndrbx, type: miscgear}
    - name: Pendant, Copper
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 8, weight: 0.05}
    - {shortcode: pipesmokin, type: miscgear}
    - name: Scabbard, sword
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 48, weight: 1}
    - {shortcode: KnSh, type: weapongear}
    - {shortcode: tankardwooden, type: miscgear}
    - {shortcode: waterskinsm, type: miscgear}
  system:
    species: human
    move: {base: 9}
    abilities:
      strength: {base: 13}
      stamina: {base: 16}
      dexterity: {base: 11}
      agility: {base: 7}
      intelligence: {base: 11}
      aura: {base: 16}
      will: {base: 12}
      eyesight: {base: 11}
      hearing: {base: 8}
      smell: {base: 10}
      voice: {base: 9}
      comeliness: {base: 8}
      morality: {base: 4}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 4}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 90}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 98}}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-skill-ridg, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 52}}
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
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 80}}
    - {model: commons-sohl-skill-hrld, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 6434}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-ltcboot}
    - {model: commons-sohl-armorgear-plgthlm}
    - {model: commons-sohl-armorgear-sgleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-sgtunic}
    - {model: commons-sohl-weapongear-haxe}
    - {model: commons-sohl-weapongear-kni}
    - {model: commons-sohl-miscgear-ankletcopper}
    - {model: commons-sohl-containergear-bgsmcvs}
    - {model: commons-sohl-miscgear-tndrbx}
    - {model: commons-sohl-miscgear-amuletcopper}
    - {model: commons-sohl-miscgear-pipesmokin}
    - {model: commons-sohl-miscgear-scabbard}
    - {model: commons-sohl-weapongear-knsh}
    - {model: commons-sohl-miscgear-tankardpew}
    - {model: commons-sohl-containergear-wtrskin}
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

**Height**: 5' 3"
**Frame**: Light
**Weight**: 208
**Size**: 8
**Comeliness**: Plain
**Complexion**: Medium
**Hair Color**: Brown
**Eye Color**: Amber
**Voice**: Average

# Dossier {#dossier}

**Age**: 49
**Culture**: Feudal
**Social Class**: Unguilded
**Sibling Rank**: 2nd child of 5
**Siblings**: FFfFm
**Parentage**: Fostered
**Estrangement**: Unpopular
**Clanhead**: Aunt/Uncle

## Notes

Modifier to Frame of -3 (from 11) {Sex=Female, Species=Human}

Modifier to AttributesAGL of +1 (from 5) {Frame=Light}

Modifier to AttributesAUR of +2 (from 14) {Sex=Female, Species=Human}

119lbs weight resulted in -2 strength mod.

Light frame resulted in +1 agility mod.

Modifier to StartingEquipment of +200 (from 31) {SocialClass=Unguilded}
