---
shortcode: jakalaronis
name: {full: Jakalaronis}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [mage, artisan]
  gender: male
  species: humanflk
  age: 39
  height: 5' 11"
  weight: 165 lbs
  frame: medium
  appearance:
    eye_color: blue
    hair_color: blonde
    skin_color: pale
    complexion: [clear]
    extra_features: []
  packFolder: extrasmages
  occupation: Mage/Water****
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 50}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 44}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 56}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 40}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 44}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 52}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 83}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 22}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 84}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 90}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 48}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 50}}
    - {shortcode: alchemy, type: skill, system: {masteryLevel: 60}}
    - {shortcode: cookery, type: skill, system: {masteryLevel: 45}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 66}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 48}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 22}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 33}}
    - {shortcode: fire, type: skill, system: {masteryLevel: 36}}
    - {shortcode: metal, type: skill, system: {masteryLevel: 28}}
    - {shortcode: earth, type: skill, system: {masteryLevel: 14}}
    - {shortcode: aether, type: skill, system: {masteryLevel: 70}}
    - {shortcode: water, type: skill, system: {masteryLevel: 108}}
    - {shortcode: healing, type: psionic, system: {masteryLevel: 33}}
    - {shortcode: hex, type: psionic, system: {masteryLevel: 30}}
    - {shortcode: medium, type: psionic, system: {masteryLevel: 31}}
    - {shortcode: mentalbolt, type: psionic, system: {masteryLevel: 87}}
    - {shortcode: pyrokinesis, type: psionic, system: {masteryLevel: 36}}
    - {shortcode: telekinesis, type: psionic, system: {masteryLevel: 33}}
    - {shortcode: transmutation, type: psionic, system: {masteryLevel: 31}}
    - {shortcode: pence, type: miscgear, system: {quantity: 1963}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: CvCloak, type: armorgear}
    - {shortcode: LLeg, type: armorgear}
    - {shortcode: CShoe, type: armorgear}
    - {shortcode: LTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - {shortcode: tndrbx, type: miscgear}
    - {shortcode: LtCap, type: armorgear}
    - name: Notebook
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 50, weight: 2}
    - {shortcode: pipesmokin, type: miscgear}
    - {shortcode: writingkitportable, type: miscgear}
    - {shortcode: spoonwooden, type: miscgear}
    - name: Unknown/broken magical item
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
  system:
    species: human
    move: {base: 10}
    abilities:
      strength: {base: 7}
      stamina: {base: 12}
      dexterity: {base: 12}
      agility: {base: 13}
      intelligence: {base: 13}
      aura: {base: 16}
      will: {base: 12}
      eyesight: {base: 7}
      hearing: {base: 18}
      smell: {base: 8}
      voice: {base: 9}
      comeliness: {base: 12}
      morality: {base: 6}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 7}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 16}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 9}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 50}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 66}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 52}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 44}}
    - {model: commons-sohl-skill-melee}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 84}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 56}}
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
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 83}}
    - {model: commons-sohl-skill-script, name: Script(Common), system: {masteryLevelBase: 90}}
    - {model: commons-sohl-mysticalability-alch, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-mtlc, system: {masteryLevelBase: 22}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 33}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 1963}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-cvcloak}
    - {model: commons-sohl-armorgear-lleg}
    - {model: commons-sohl-armorgear-cshoe}
    - {model: commons-sohl-armorgear-ltunic}
    - {model: commons-sohl-weapongear-kni}
    - {model: commons-sohl-miscgear-tndrbx}
    - {model: commons-sohl-armorgear-ltcap}
    - {model: commons-sohl-miscgear-booktrvl}
    - {model: commons-sohl-miscgear-pipesmokin}
    - {model: commons-sohl-miscgear-scribekit}
    - {model: commons-sohl-miscgear-spoonpewte}
    - {name: Unknown/broken magical item, type: miscgear, system: {value: 0, weight: 1}}
    - {name: Fire, type: affiliation, system: {shortcode: fire, subType: arcane}}
    - {name: Metal, type: affiliation, system: {shortcode: metal, subType: arcane}}
    - {name: Earth, type: affiliation, system: {shortcode: earth, subType: arcane}}
    - {name: Aether, type: affiliation, system: {shortcode: aether, subType: arcane}}
    - {name: Water, type: affiliation, system: {shortcode: water, subType: arcane}}
    - name: Fire
      type: skill
      system:
        subType: mystical
        shortcode: fire
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 36
    - name: Metal
      type: skill
      system:
        subType: mystical
        shortcode: metal
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 28
    - name: Earth
      type: skill
      system:
        subType: mystical
        shortcode: earth
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 14
    - name: Aether
      type: skill
      system:
        subType: mystical
        shortcode: aether
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 70
    - name: Water
      type: skill
      system:
        subType: mystical
        shortcode: water
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 108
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

**Height**: 5' 11"
**Frame**: Medium
**Weight**: 165
**Size**: 6
**Comeliness**: Average
**Complexion**: Pale
**Hair Color**: Blond
**Eye Color**: Blue
**Voice**: Average

# Dossier {#dossier}

**Age**: 39
**Culture**: Feudal
**Social Class**: Serf
**Sibling Rank**: Eldest of 5
**Siblings**: MFFMM
**Parentage**: Adopted
**Estrangement**: Popular
**Clanhead**: Father's Father/Mother

## Notes

Eldest gets +5 on estrangement roll.

Modifier to EyeColor of -25 (from 33) {Complexion=Pale, Species=Human}

165lbs weight resulted in +1 strength mod.

Modifier to StartingEquipment of +100 (from 66) {SocialClass=Serf}
