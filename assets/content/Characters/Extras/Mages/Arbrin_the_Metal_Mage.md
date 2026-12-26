---
shortcode: arbrinthemetalmage
name: {full: Arbrin the Metal Mage}
type: being
subType: npc
tags: []
data:
  templatePriority: 1
  archetypes: [mage, artisan]
  gender: male
  species: humanflk
  age: 38
  height: 5' 5"
  weight: 112 lbs
  frame: scant
  appearance:
    eye_color: hazel
    hair_color: brown
    skin_color: fair
    complexion: [clear]
    extra_features: []
  packFolder: extrasmages
  occupation: Mage/Metal***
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
    - {shortcode: condition, type: skill, system: {masteryLevel: 66}}
    - {shortcode: jumping, type: skill, system: {masteryLevel: 48}}
    - {shortcode: stealth, type: skill, system: {masteryLevel: 39}}
    - {shortcode: throwing, type: skill, system: {masteryLevel: 40}}
    - {shortcode: awareness, type: skill, system: {masteryLevel: 40}}
    - {shortcode: intrigue, type: skill, system: {masteryLevel: 45}}
    - {shortcode: language, type: skill, name: "Language(Common)", system: {masteryLevel: 94}}
    - {shortcode: oratory, type: skill, system: {masteryLevel: 22}}
    - {shortcode: rhetoric, type: skill, system: {masteryLevel: 33}}
    - {shortcode: singing, type: skill, system: {masteryLevel: 36}}
    - {shortcode: script, type: skill, name: Script(Common), system: {masteryLevel: 94}}
    - {shortcode: initiative, type: skill, system: {masteryLevel: 65}}
    - {shortcode: unarmed, type: skill, system: {masteryLevel: 60}}
    - {shortcode: folklore, type: skill, system: {masteryLevel: 60}}
    - {shortcode: lockcraft, type: skill, system: {masteryLevel: 48}}
    - {shortcode: mathematics, type: skill, system: {masteryLevel: 28}}
    - {shortcode: metalcraft, type: skill, system: {masteryLevel: 36}}
    - {shortcode: mining, type: skill, name: Mineralogy (Mining), system: {masteryLevel: 20}}
    - {shortcode: weaponcraft, type: skill, system: {masteryLevel: 36}}
    - {shortcode: fire, type: skill, system: {masteryLevel: 39}}
    - {shortcode: metal, type: skill, system: {masteryLevel: 80}}
    - {shortcode: aether, type: skill, system: {masteryLevel: 112}}
    - {shortcode: water, type: skill, system: {masteryLevel: 38}}
    - {shortcode: charm, type: psionic, system: {masteryLevel: 32}}
    - {shortcode: clairvoyance, type: psionic, system: {masteryLevel: 32}}
    - {shortcode: healing, type: psionic, system: {masteryLevel: 58}}
    - {shortcode: hex, type: psionic, system: {masteryLevel: 58}}
    - {shortcode: medium, type: psionic, system: {masteryLevel: 33}}
    - {shortcode: mentalbolt, type: psionic, system: {masteryLevel: 41}}
    - {shortcode: negation, type: psionic, system: {masteryLevel: 34}}
    - {shortcode: prescience, type: psionic, system: {masteryLevel: 58}}
    - {shortcode: sensitivity, type: psionic, system: {masteryLevel: 36}}
    - {shortcode: pence, type: miscgear, system: {quantity: 1597}}
    - {shortcode: pursebuckram, type: containergear}
    - {shortcode: CvCloak, type: armorgear}
    - {shortcode: CHood, type: armorgear}
    - {shortcode: LLeg, type: armorgear}
    - {shortcode: CShoe, type: armorgear}
    - {shortcode: LTunic, type: armorgear}
    - {shortcode: Kni, type: weapongear}
    - name: Fertility/Love charm
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
    - name: Rod of Scintillating Doom
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
    - {shortcode: backbagsmcanvas, type: containergear}
    - {shortcode: beltpouchl3, type: containergear}
    - {shortcode: tndrbx, type: miscgear}
    - {shortcode: LtCap, type: armorgear}
    - name: Lockpick kit
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 24, weight: 1}
    - name: Notebook
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {value: 50, weight: 2}
    - name: Unknown/broken magical item
      type: miscgear
      data: {icon: sohl-none-icon-miscgear}
      system: {weight: 1, value: 0}
  system:
    species: human
    move: {base: 11}
    abilities:
      strength: {base: 8}
      stamina: {base: 14}
      dexterity: {base: 14}
      agility: {base: 15}
      intelligence: {base: 15}
      aura: {base: 18}
      will: {base: 13}
      eyesight: {base: 9}
      hearing: {base: 13}
      smell: {base: 4}
      voice: {base: 7}
      comeliness: {base: 12}
      morality: {base: 11}
sohl:
  items:
    - {model: commons-sohl-attribute-str, system: {scoreBase: 8}}
    - {model: commons-sohl-attribute-end, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-dex, system: {scoreBase: 14}}
    - {model: commons-sohl-attribute-agl, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-per, system: {scoreBase: 6}}
    - {model: commons-sohl-attribute-snt, system: {scoreBase: 4}}
    - {model: commons-sohl-attribute-cml, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-aur, system: {scoreBase: 18}}
    - {model: commons-sohl-attribute-wil, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-rea, system: {scoreBase: 15}}
    - {model: commons-sohl-attribute-cre, system: {scoreBase: 12}}
    - {model: commons-sohl-attribute-emp, system: {scoreBase: 13}}
    - {model: commons-sohl-attribute-elo, system: {scoreBase: 9}}
    - {model: commons-sohl-attribute-mor, system: {scoreBase: 11}}
    - {model: commons-sohl-attribute-voi, system: {scoreBase: 7}}
    - {model: commons-sohl-skill-archery}
    - {model: commons-sohl-skill-awar, system: {masteryLevelBase: 40}}
    - {model: commons-sohl-skill-chrm}
    - {model: commons-sohl-skill-clmb, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-cmd}
    - {model: commons-sohl-skill-cook}
    - {model: commons-sohl-skill-dnce}
    - {model: commons-sohl-skill-dscr}
    - {model: commons-sohl-skill-draw}
    - {model: commons-sohl-skill-folklr, system: {masteryLevelBase: 60}}
    - {model: commons-sohl-skill-guil}
    - {model: commons-sohl-skill-init, system: {masteryLevelBase: 65}}
    - {model: commons-sohl-skill-shok}
    - {model: commons-sohl-skill-intr, system: {masteryLevelBase: 45}}
    - {model: commons-sohl-skill-jump, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-melee}
    - {model: commons-sohl-skill-dge}
    - {model: commons-sohl-skill-pysn}
    - {model: commons-sohl-skill-ridg}
    - {model: commons-sohl-skill-sing, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-stlth, system: {masteryLevelBase: 39}}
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
    - {model: commons-sohl-skill-lang, name: "Language(Common)", system: {masteryLevelBase: 94}}
    - {model: commons-sohl-skill-script, name: Script(Common), system: {masteryLevelBase: 94}}
    - {model: commons-sohl-skill-lock, system: {masteryLevelBase: 48}}
    - {model: commons-sohl-skill-math, system: {masteryLevelBase: 28}}
    - {model: commons-sohl-skill-mtlc, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-skill-wpnc, system: {masteryLevelBase: 36}}
    - {model: commons-sohl-miscgear-pence, system: {quantity: 1597}}
    - {model: commons-sohl-containergear-pouchbuckram}
    - {model: commons-sohl-armorgear-cvcloak}
    - {model: commons-sohl-armorgear-chood}
    - {model: commons-sohl-armorgear-lleg}
    - {model: commons-sohl-armorgear-cshoe}
    - {model: commons-sohl-armorgear-ltunic}
    - {model: commons-sohl-weapongear-kni}
    - {name: Fertility/Love charm, type: miscgear, system: {value: 0, weight: 1}}
    - {name: Rod of Scintillating Doom, type: miscgear, system: {value: 0, weight: 1}}
    - {model: commons-sohl-containergear-bgsmcvs}
    - {model: commons-sohl-containergear-beltpouchl3}
    - {model: commons-sohl-miscgear-tndrbx}
    - {model: commons-sohl-armorgear-ltcap}
    - {model: commons-sohl-miscgear-lkpickkit}
    - {model: commons-sohl-miscgear-booktrvl}
    - {name: Unknown/broken magical item, type: miscgear, system: {value: 0, weight: 1}}
    - {name: Fire, type: affiliation, system: {shortcode: fire, subType: arcane}}
    - {name: Metal, type: affiliation, system: {shortcode: metal, subType: arcane}}
    - {name: Aether, type: affiliation, system: {shortcode: aether, subType: arcane}}
    - {name: Water, type: affiliation, system: {shortcode: water, subType: arcane}}
    - name: Fire
      type: skill
      system:
        subType: mystical
        shortcode: fire
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 39
    - name: Metal
      type: skill
      system:
        subType: mystical
        shortcode: metal
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 80
    - name: Aether
      type: skill
      system:
        subType: mystical
        shortcode: aether
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 112
    - name: Water
      type: skill
      system:
        subType: mystical
        shortcode: water
        skillBaseFormula: sb(attr.aur, attr.rea)
        masteryLevelBase: 38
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
**Frame**: Scant
**Weight**: 112
**Size**: 5
**Comeliness**: Average
**Complexion**: Fair
**Hair Color**: Brown
**Eye Color**: Hazel
**Voice**: Unpleasant

# Dossier {#dossier}

**Age**: 38
**Culture**: Feudal
**Social Class**: Serf
**Sibling Rank**: 3rd child of 5
**Siblings**: FFMFM
**Parentage**: Offspring
**Offspring**: Both parents alive and living together
**Estrangement**: Average
**Clanhead**: Aunt/Uncle

## Notes

Modifier to AttributesAGL of +2 (from 11) {Frame=Scant}

Modifier to HairColor of +25 (from 28) {Complexion=Fair, Species=Human}

Modifier to EyeColor of -10 (from 71) {Complexion=Fair, Species=Human}

112lbs weight resulted in -2 strength mod.

Scant frame resulted in +2 agility mod.

Modifier to StartingEquipment of +100 (from 1) {SocialClass=Serf}
