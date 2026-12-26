---
shortcode: koral
name: {full: Koral}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [cleric, woodsman]
  gender: male
  species: humanflk
  age: 28
  height: 5' 10"
  weight: 176 lbs
  frame: heavy
  appearance:
    eye_color: blue
    hair_color: black
    skin_color: medium
    complexion: [clear]
    extra_features: []
  packFolder: extrasunguilded
  occupation: Shaman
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 44}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 55}}
    - {shortcode: dancing, type: skill, system: {masteryLevel: 36}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 40}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 30}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 65}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 52}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 40}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 80}}
    - {shortcode: mentalconflict, type: skill, system: {masteryLevel: 40}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 36}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 40}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 32}}
    - {shortcode: spear, type: skill, system: {masteryLevel: 28}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 52}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 24}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 50}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 33}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 66}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 39}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 48}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 22}}
    - {shortcode: weatherlore, type: skill, system: {masteryLevel: 48}}
    - name: Tribal
      type: skill
      data: {icon: icon-delapouitecircle}
      system: {type: Ritual, skillBase.value: 12, masteryLevel: 72, ritual.piety: 19}
    - {shortcode: pence, type: miscgear, system: {quantity: 804}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LtCBoot, type: armorgear}
    - {shortcode: LtCloak, type: armorgear}
    - {shortcode: WClk, type: armorgear}
    - {shortcode: WLeg, type: armorgear}
    - {shortcode: LtShoe, type: armorgear}
    - {shortcode: WTunic, type: armorgear}
    - {shortcode: Dgr, type: weapongear}
    - {shortcode: Spr, type: weapongear, system: {quantity: 0}}
    - {shortcode: SprThr, type: missilegear, name: Spear (thrown)}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: quiverlgsh, type: miscgear}
    - {shortcode: spoonpewte, type: miscgear}
    - {shortcode: tankardpew, type: miscgear}
  system:
    species: human
    move: {base: 6}
    abilities:
      strength: {base: 15}
      stamina: {base: 9}
      dexterity: {base: 12}
      agility: {base: 8}
      intelligence: {base: 11}
      aura: {base: 12}
      will: {base: 9}
      eyesight: {base: 12}
      hearing: {base: 15}
      smell: {base: 12}
      voice: {base: 10}
      comeliness: {base: 15}
      morality: {base: 8}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 10}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-melee, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 65}}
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
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 804}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-ltcboot}
    - {model: commons-sohl-armorgear-ltcloak}
    - {model: commons-sohl-armorgear-wclk}
    - {model: commons-sohl-armorgear-wleg}
    - {model: commons-sohl-armorgear-ltshoe}
    - {model: commons-sohl-armorgear-wtunic}
    - {model: commons-sohl-weapongear-dgr}
    - {model: commons-sohl-weapongear-spr, system: {quantity: 0}}
    - {model: commons-sohl-containergear-beltpouchl3}
    - {model: commons-sohl-containergear-quiverlgsh}
    - {model: commons-sohl-miscgear-spoonpewte}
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

**Height**: 5' 10"
**Frame**: Heavy
**Weight**: 176
**Size**: 7
**Comeliness**: Attractive
**Complexion**: Medium
**Hair Color**: Black
**Eye Color**: Blue
**Voice**: Average

# Dossier {#dossier}

**Age**: 28
**Culture**: Feudal
**Social Class**: Noble
**Sibling Rank**: 2nd child of 6
**Siblings**: MMMMff
**Parentage**: Offspring
**Offspring**: Both parents alive and living together
**Estrangement**: Favorite
**Clanhead**: Great Great Grandfather's Distant Relation
**Medical**: *Parasites

## Notes

Modifier to AttributesAGL of -1 (from 10) {Frame=Heavy}

Noble Blood results in +2 inches in height.

Parastites cause special penalty to Rhetoric and Lovecraft until cured.

176lbs weight resulted in +2 strength mod.

Heavy frame resulted in -1 agility mod.

Modifier to StartingEquipment of +400 (from 49) {SocialClass=Noble}
