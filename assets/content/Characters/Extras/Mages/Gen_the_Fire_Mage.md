---
shortcode: genthefiremage
name: {full: Gen the Fire Mage}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [mage, woodsman]
  gender: male
  species: humanflk
  age: 36
  height: 5' 9"
  weight: 157 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: blonde
    skin_color: fair
    complexion: [clear]
    extra_features: []
  packFolder: extrasmages
  occupation: Mage/Fire****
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
    - {shortcode: climbing, type: skill, system: {masteryLevel: 65}}
    - {shortcode: condition, type: skill, system: {masteryLevel: 60}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 54}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 27}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 44}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 40}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 52}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 61}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 24}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 44}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 32}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 94}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 66}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 65}}
    - {shortcode: agriculture, type: skill, system: {masteryLevel: 39}}
    - {shortcode: animalcraft, type: skill, system: {masteryLevel: 30}}
    - {shortcode: embalming, type: skill, system: {masteryLevel: 44}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 55}}
    - {shortcode: foraging, type: skill, system: {masteryLevel: 39}}
    - {shortcode: herblore, type: skill, system: {masteryLevel: 65}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 48}}
    - {shortcode: physician, type: skill, system: {masteryLevel: 24}}
    - {shortcode: survival, type: skill, system: {masteryLevel: 42}}
    - {shortcode: tracking, type: skill, system: {masteryLevel: 24}}
    - {shortcode: fire, type: skill, system: {masteryLevel: 112}}
    - {shortcode: metal, type: skill, system: {masteryLevel: 32}}
    - {shortcode: aether, type: skill, system: {masteryLevel: 98}}
    - {shortcode: air, type: skill, system: {masteryLevel: 16}}
    - {shortcode: water, type: skill, system: {masteryLevel: 12}}
    - {shortcode: psyche, type: skill, system: {masteryLevel: 14}}
    - {shortcode: pence, type: miscgear, system: {quantity: 1899}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: LLeg, type: armorgear}
    - {shortcode: CShoe, type: armorgear}
    - {shortcode: LTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - name: Fertility/Love charm
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
    - name: Mantle of Everlasting Balm
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
    - {shortcode: tndrbx, type: miscgear}
    - {shortcode: LtCap, type: armorgear}
    - name: Notebook
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 50, weight: 2}
    - {shortcode: firstaidbagwinstruments, type: miscgear}
    - {shortcode: writingkitportable, type: miscgear}
    - {shortcode: spoonwooden, type: miscgear}
    - {shortcode: tankardwooden, type: miscgear}
  system:
    species: human
    move: {base: 7}
    abilities:
      strength: {base: 11}
      stamina: {base: 11}
      dexterity: {base: 14}
      agility: {base: 9}
      intelligence: {base: 13}
      aura: {base: 16}
      will: {base: 12}
      eyesight: {base: 10}
      hearing: {base: 8}
      smell: {base: 7}
      voice: {base: 8}
      comeliness: {base: 15}
      morality: {base: 9}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 10}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 8}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 55}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 54}}
    - {model: commons-sohl-skill-melee}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 32}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 27}}
    - {model: commons-sohl-skill-srvl, system: {masteryLevelBase: 42}}
    - {model: commons-sohl-skill-spirit}
    - {model: commons-sohl-skill-swim}
    - {model: commons-sohl-skill-thtcs}
    - {model: commons-sohl-skill-thro, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-bflkbite}
    - {model: commons-sohl-skill-bflkgrab}
    - {model: commons-sohl-skill-bflkheadbutt}
    - {model: commons-sohl-skill-bflkkick}
    - {model: commons-sohl-skill-limbblock}
    - {model: commons-sohl-skill-press}
    - {model: commons-sohl-skill-bflkpunch}
    - {model: commons-sohl-skill-trip}
    - {model: commons-sohl-mysticalability-sprt}
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 61}}
    - {model: commons-sohl-skill-script, name: Script(Common), system: {masteryLevelBase: 94}}
    - {model: commons-sohl-skill-agri, system: {masteryLevelBase: 39}}
    - {model: commons-sohl-skill-anmcft, system: {masteryLevelBase: 30}}
    - {model: commons-sohl-skill-embl, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-herb, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-trak, system: {masteryLevelBase: 24}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 1899}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-lleg}
    - {model: commons-sohl-armorgear-cshoe}
    - {model: commons-sohl-armorgear-ltunic}
    - {model: commons-sohl-weapongear-kni}
    - {name: Fertility/Love charm, type: miscgear, system: {value: 0, weight: 1}}
    - {name: Mantle of Everlasting Balm, type: miscgear, system: {value: 0, weight: 1}}
    - {model: commons-sohl-miscgear-tndrbx}
    - {model: commons-sohl-armorgear-ltcap}
    - {model: commons-sohl-miscgear-booktrvl}
    - {model: commons-sohl-miscgear-medsupil}
    - {model: commons-sohl-miscgear-scribekit}
    - {model: commons-sohl-miscgear-spoonpewte}
    - {model: commons-sohl-miscgear-tankardpew}
    - {name: Fire, type: affiliation, system: {shortcode: fire, subType: arcane}}
    - {name: Metal, type: affiliation, system: {shortcode: metal, subType: arcane}}
    - {name: Aether, type: affiliation, system: {shortcode: aether, subType: arcane}}
    - {name: Air, type: affiliation, system: {shortcode: air, subType: arcane}}
    - {name: Water, type: affiliation, system: {shortcode: water, subType: arcane}}
    - {name: Psyche, type: affiliation, system: {shortcode: psyche, subType: arcane}}
    - name: Fire
      type: skill
      system:
        subType: mystical
        shortcode: fire
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 112
    - name: Metal
      type: skill
      system:
        subType: mystical
        shortcode: metal
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 32
    - name: Aether
      type: skill
      system:
        subType: mystical
        shortcode: aether
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 98
    - name: Air
      type: skill
      system:
        subType: mystical
        shortcode: air
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 16
    - name: Water
      type: skill
      system:
        subType: mystical
        shortcode: water
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 12
    - name: Psyche
      type: skill
      system:
        subType: mystical
        shortcode: psyche
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 14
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

**Height**: 5' 9"
**Frame**: Medium
**Weight**: 157
**Size**: 6
**Comeliness**: Attractive
**Complexion**: Fair
**Hair Color**: Blond
**Eye Color**: Blue
**Voice**: Unpleasant

# Dossier {#dossier}

**Age**: 36
**Culture**: Feudal
**Social Class**: Serf
**Sibling Rank**: 3rd child of 10
**Siblings**: FFMfffMFFf
**Parentage**: Offspring
**Offspring**: Both parents alive and living together
**Estrangement**: Outcast
**Clanhead**: Aunt/Uncle

## Notes

Modifier to HairColor of +25 (from 62) {Complexion=Fair, Species=Human}

Modifier to EyeColor of -10 (from 35) {Complexion=Fair, Species=Human}

157lbs weight resulted in +1 strength mod.

Modifier to StartingEquipment of +100 (from 71) {SocialClass=Serf}
