---
title: Document
image: "*test*"
tags: [ Document ]
layout:
  - type: header
    text: Generic
    above: Type
  - type: columns
    keys:
      [
        Related Location,
        Related Myth,
        Document Authors,
        Signatories (Characters),
        Signatories  (Organizations)
      ]
  - type: header
    text: Historical Detials
    above: Authoring Date
  - type: columns
    keys: [ Authoring Date, Ratification Date, Expiration Date ]
Type: >-
  <select name="DocumentType" id="DocumentType">
    <option value=" "> </option>
    <option value="Announcement, Invitation">Announcement, Invitation</option>
    <option value="Announcement, RSVP">Announcement, RSVP</option>
    <option value="Certificate, Civil">Certificate, Civil</option>
    <option value="Certificate, Professional">Certificate, Professional</option>
    <option value="Certificate, Education (Degree)">Certificate, Education (Degree)</option>
    <option value="Contract, Private">Contract, Private</option>
    <option value="Contract, Civil">Contract, Civil</option>
    <option value="Decree, Royal">Decree, Royal</option>
    <option value="Decree, Religious">Decree, Religious</option>
    <option value="Decree, Governmental">Decree, Governmental</option>
    <option value="Entertainment, Game">Entertainment, Game</option>
    <option value="Entertainment, Generic">Entertainment, Generic</option>
    <option value="Entertainment, Movie">Entertainment, Movie</option>
    <option value="Entertainment, Show">Entertainment, Show</option>
    <option value="Entertainment, Series">Entertainment, Series</option>
    <option value="Guide, Generic">Guide, Generic</option>
    <option value="Guide, How-to">Guide, How-to</option>
    <option value="Identification, Private">Identification, Private</option>
    <option value="Identification, Civil (Passport/ID Card)">Identification, Civil (Passport/ID Card)</option>
    <option value="Imagery, Artistic">Imagery, Artistic</option>
    <option value="Imagery, Religious">Imagery, Religious</option>
    <option value="Imagery, Graphic Novel / Comic Book">Imagery, Graphic Novel / Comic Book</option>
    <option value="Journal, Personal">Journal, Personal</option>
    <option value="Journal, Scientific">Journal, Scientific</option>
    <option value="Journal, Medical">Journal, Medical</option>
    <option value="Leaked Original">Leaked Original</option>
    <option value="Licence, Civil">Licence, Civil</option>
    <option value="Licence, Professional">Licence, Professional</option>
    <option value="Licence, Private (Letter of Marque)">Licence, Private (Letter of Marque)</option>
    <option value="Manual, Professional Skills">Manual, Professional Skills</option>
    <option value="Manual, Military">Manual, Military</option>
    <option value="Manual, Artistic">Manual, Artistic</option>
    <option value="Manual, Martial Art / Combat">Manual, Martial Art</option>
    <option value="Manual, Culinary">Manual, Culinary</option>
    <option value="Manual, Magical / Occult">Manual, Magical / Occult</option>
    <option value="Manual, Scientific">Manual, Scientific</option>
    <option value="Manual, Technical / Blueprint">Manual, Technical / Blueprint</option>
    <option value="Manual, Musical">Manual, Musical</option>
    <option value="Manual, Linguistic (Lexicon)">Manual, Linguistic (Lexicon)</option>
    <option value="Manuscript, Religious">Manuscript, Religious</option>
    <option value="Manuscript, Historical">Manuscript, Historical</option>
    <option value="Manuscript, Legal">Manuscript, Legal</option>
    <option value="Manuscript, Magical (Tome/Scroll)">Manuscript, Magical (Tome/Scroll)</option>
    <option value="Manuscript, Musical">Manuscript, Musical</option>
    <option value="Manuscript, Artistic">Manuscript, Artistic</option>
    <option value="Manuscript, Literature">Manuscript, Literature</option>
    <option value="Map, Geological">Map, Geological</option>
    <option value="Map, Geopolitical">Map, Geopolitical</option>
    <option value="Map, Topographic">Map, Topographic</option>
    <option value="Map, Survey">Map, Survey</option>
    <option value="Map, Military">Map, Military</option>
    <option value="Map, Historical">Map, Historical</option>
    <option value="Map, Weather">Map, Weather</option>
    <option value="Map, Economic">Map, Economic</option>
    <option value="Map, Star Chart">Map, Star Chart</option>
    <option value="Map, Thematic">Map, Thematic</option>
    <option value="Map, Artistic">Map, Artistic</option>
    <option value="Map, Atlas">Map, Atlas</option>
    <option value="Map, Floorplan">Map, Floorplan</option>
    <option value="Map, Treasure">Map, Treasure</option>
    <option value="Other, Flyer">Other, Flyer</option>
    <option value="Other, Poster">Other, Poster</option>
    <option value="Record, Patent">Record, Patent</option>
    <option value="Record, Culinary (Menu)">Record, Culinary (Menu)</option>
    <option value="Record, Judicial">Record, Judicial</option>
    <option value="Record, Public">Record, Public</option>
    <option value="Record, Financial (Bill, Invoice, Fine, etc)">Record, Financial (Bill, Invoice, Fine, etc)</option>
    <option value="Record, Deed">Record, Deed</option>
    <option value="Record, Title">Record, Title</option>
    <option value="Record, Employment">Record, Employment</option>
    <option value="Record, Historical">Record, Historical</option>
    <option value="Record, Musical (Music, Sheet)">Record, Musical (Music, Sheet)</option>
    <option value="Record, Memo">Record, Memo</option>
    <option value="Record, Logbook">Record, Logbook</option>
    <option value="Record, Buisness Accounts">Record, Buisness Accounts</option>
    <option value="Record, Research Notes">Record, Research Notes</option>
    <option value="Record, Transcript (Communication)">Record, Transcript</option>
    <option value="Report, Civil">Record, Civil</option>
    <option value="Report, Military"Record, Military></option>
    <option value="Report, Scientific">Record, Scientific</option>
    <option value="Report, Intelligence">Report, Intelligence</option>
    <option value="Report, Financial">Report, Financial</option>
    <option value="Report, Manifest">Report, Manifest</option>
    <option value="Report, Incident">Report, Incident</option>
    <option value="Statement, Political (Manifesto)">Statement, Political (Manifesto)</option>
    <option value="Statement, Financial">Statement, Financial</option>
    <option value="Statement, Inscription / Graffiti">Statement, Inscription / Graffiti</option>
    <option value="Statement, Artistic">Statement, Artistic</option>
    <option value="Study, Scientific">Study, Scientific</option>
    <option value="Study, Artistic">Study, Artistic</option>
    <option value="Study, Historical">Study, Historical</option>
    <option value="Study, Magical">Study, Magical</option>
    <option value="Study, Religious">Study, Religious</option>
    <option value="Text, Religious">Text, Religious</option>
    <option value="Text, Philosophical">Text, Philosophical</option>
    <option value="Text, Literary (Novel/Poetry)">Text, Literary (Novel/Poetry)</option>
    <option value="Text, Legislative">Text, Legislative</option>
    <option value="Text, Letter">Text, Letter</option>
    <option value="Text, Literature">Text, Literature</option>
    <option value="Text, Newspaper">Text, Newspaper</option>
    <option value="Text, Magazine">Text, Magazine</option>
    <option value="Textbook">Textbook</option>
    <option value="Treaty, Diplomatic">Treaty, Diplomatic</option>
    <option value="Treaty, Trade">Treaty, Trade</option>
    <option value="Warrant, Royal">Warrant, Royal</option>
    <option value="Warrant, Civil">Warrant, Civil</option>
    <option value="Warrant, Arrest">Warrant, Arrest</option>
    <option value="Warrant, Wanted / Search">Warrant, Wanted / Search</option>
  </select>
Medium: >-
  <select name="Medium" id="Medium">
    <option value=" "> </option>
    <option value="Analog Recording, Audio">Analog Recording, Audio</option>
    <option value="Analog Recording, Video">Analog Recording, Video</option>
    <option value="Canvas">Canvas</option>
    <option value="Clay">Clay</option>
    <option value="Collage / Various">Collage / Various</option>
    <option value="Crystal, Photonic">Crystal, Photonic</option>
    <option value="Crystal, Magical">Crystal, Magical</option>
    <option value="Crystal, Psionic">Crystal, Psionic</option>
    <option value="Digital Recording, Text">Digital Recording, Text</option>
    <option value="Digital Recording, Audio">Digital Recording, Audio</option>
    <option value="Digital Recording, Video">Digital Recording, Video</option>
    <option value="Digital Recording, Various">Digital Recording, Various</option>
    <option value="Digital, Holographic">Digital, Holographic</option>
    <option value="Embroidered">Embroidered</option>
    <option value="Glass / Stained Glass">Glass / Stained Glass</option>
    <option value="Invisible">Invisible</option>
    <option value="Metal">Metal</option>
    <option value="Organic">Organic</option>
    <option value="Oral Tradition / Word of Mouth">Oral Tradition / Word of Mouth</option>
    <option value="Paper">Paper</option>
    <option value="Papyrus">Papyrus</option>
    <option value="Psionic">Psionic</option>
    <option value="Stone">Stone</option>
    <option value="Vellum / Skin">Vellum / Skin</option>
    <option value="Wood">Wood</option>
  </select>
Related Location: ""
Related Myth: ""
Document Authors: ""
Signatories (Characters): ""
Signatories  (Organizations): ""
Authoring Date: ""
Ratification Date: ""
Expiration Date: ""
---

# {{title}}

### Pronunciation

### Subheading

### Credits
---

# Storyteller Notes
***type public notes here***

||secrets||
---
<hr>
<br>

<!--------------------
TABS START
      To easily change tab names, find and replace each of the below items:
          Tab 1
          Tab 2
          Tab 3
          Tab 4
-------------------->
<div style="position: relative; margin-bottom: 20px;">
<div style="width: 100%; display: flex;">

<!--------------------
FIRST TAB
-------------------->
<div style="width: 10%;">
  <details name="Tabs" open>
    <summary style="position: relative;">
      <span style="display: block; background: var(--color-background-secondary); border: 1px solid var(--color-border-primary); border-right: 0px; text-align: center; padding-top: 10px; padding-bottom: 10px; user-select: none; transform: translateY(-25px); margin-left: -1px;">
        Generic
      </span>
    </summary>
<!--- TAB HIGHLIGHTER --->
    <div style="position: absolute; width: 10%; display: block; background: var(--color-background-tertiary); margin-top: -77px; margin-left: -1px; padding-top: 10px; padding-bottom: 10px; text-align: center; border: 1px solid var(--color-border-primary); user-select: none;">
      Generic
  </div>
    <div style="position: relative; width: 1000%; display: block; border: 1px solid var(--color-border-primary); background: var(--color-background-primary); transform: translateY(-25px); left: 0; right: 0; margin-left: -1px;">
      <div style="padding: 10px;">
<!--- CONTENT IN FIRST TAB --->

## Purpose
#### What is the purpose of the document? What prompted its creation? What is it trying to achieve?

      </div>
    </div>
  </details>
</div>

<!--------------------
SECOND TAB
-------------------->
<div style="width: 10%;">
  <details name="Tabs" open>
    <summary style="position: relative;">
      <span style="display: block; background: var(--color-background-secondary); border: 1px solid var(--color-border-primary); border-right: 0px; text-align: center; padding-top: 10px; padding-bottom: 10px; user-select: none; transform: translateY(-25px); margin-left: -1px;">
        Structure
      </span>
    </summary>
<!--- TAB HIGHLIGHTER --->
    <div style="position: absolute; width: 10%; display: block; background: var(--color-background-tertiary); margin-top: -77px; margin-left: -1px; padding-top: 10px; padding-bottom: 10px; text-align: center; border: 1px solid var(--color-border-primary); user-select: none;">
      Structure
    </div>
    <div style="position: relative; width: 1000%; display: block; border: 1px solid var(--color-border-primary); background: var(--color-background-primary); transform: translateY(-25px) translateX(-9.9%); left: 0; right: 0; margin-left: -1px;">
      <div style="padding: 10px;">
<!--- CONTENT IN SECOND TAB --->

## Clauses
#### How is your content divided and catagorised in the document? What is contained within each section?

## Caveats
#### Caveats define the perametres and consequences of certain actions relevant to the document: e.g. "this agreement will last for 10 days", or "we will break your leg if the money isn't returned in two weeks".

## Legal Status
#### Under which laws, and whose juristiction, is the document valid?

## Publication Status
#### Is the document publicly accessible, private, or completely clandestine?

## References
#### Which other documents are referenced within this one, and in which capacity?

      </div>
    </div>
  </details>
</div>

<!--------------------
THIRD TAB
-------------------->
<div style="width: 10%;">
  <details name="Tabs" open>
    <summary style="position: relative;">
      <span style="display: block; background: var(--color-background-secondary); border: 1px solid var(--color-border-primary); border-right: 0px; text-align: center; padding-top: 10px; padding-bottom: 10px; user-select: none; transform: translateY(-25px); margin-left: -1px;">
        Historical Details
      </span>
    </summary>
<!--- TAB HIGHLIGHTER --->
    <div style="position: absolute; width: 10%; display: block; background: var(--color-background-tertiary); margin-top: -77px; margin-left: -1px; padding-top: 10px; padding-bottom: 10px; text-align: center; border: 1px solid var(--color-border-primary); user-select: none;">
      Historical Details
  </div>
    <div style="position: relative; width: 1000%; display: block; border: 1px solid var(--color-border-primary); background: var(--color-background-primary); transform: translateY(-25px) translateX(-19.9%); left: 0; right: 0; margin-left: -1px;">
      <div style="padding: 10px;">
<!--- CONTENT IN THIRD TAB --->

## Background
#### What is the cultural, historical and political background for this document? Does it end a war, mark the subjugation of a people or define a contract between two entities?

## History
#### What relevant history preceeds or is attached to this document? Did it start a magical revolution (e.g. the banning of Necromancy), or change the power that a King holds over his barons (e.g. Magna Carta) ?

## Public Reaction
#### How did the public react? Were they thrilled, excited, angry or bananas?

## Legacy
#### What are the long-lasting repercussions of the document? Is it a national embarassment or treasure? What kind of precedent did the document set?

## Term
#### What is (or was) the effective duration of the document's content? Did it last a day, a week or a hundred years?



      </div>
    </div>
  </details>
</div>

<!--------------------
FOURTH TAB
-------------------->
<div style="width: 10%;">
  <details name="Tabs" open>
    <summary style="position: relative;">
      <span style="display: block; background: var(--color-background-secondary); border: 1px solid var(--color-border-primary); text-align: center; padding-top: 10px; padding-bottom: 10px; user-select: none; transform: translateY(-25px); margin-left: -1px;">
        Actual Contents
      </span>
    </summary>
<!--- TAB HIGHLIGHTER --->
    <div style="position: absolute; width: 10%; display: block; background: var(--color-background-tertiary); margin-top: -77px; margin-left: -1px; padding-top: 10px; padding-bottom: 10px; text-align: center; border: 1px solid var(--color-border-primary); user-select: none;">
      Actual Contents
  </div>
    <div style="position: relative; width: 1000%; display: block; border: 1px solid var(--color-border-primary); background: var(--color-background-primary); transform: translateY(-25px) translateX(-29.8%); left: 0; right: 0; margin-left: -1px;">
      <div style="padding: 10px;">
<!--- CONTENT IN FOURTH TAB --->

#### Insert Contents of Actual Document or Image of Document
  
      </div>
    </div>
  </details>
</div>

</div>
</div>
<!--------------------
TABS END
-------------------->

---
# Footnotes
---
# Author Notes

