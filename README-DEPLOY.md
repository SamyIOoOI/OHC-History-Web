# History Web AdSense update: what changed

Nothing here has been deployed. Unzip the core zip and every images part zip over your repo root (same paths), run `npx eleventy`, check, then push.

Total files: 113 text and config files, plus 993 new article images (in several part zips)

## Build config and template (citation markers, source anchors, up to 8 sources per topic, citation CSS) (2)

- .eleventy.js
- _includes/topic.njk

## Article data (_data): 744 topics now have article, description and keywords, with cite markers and appended sources (18)

- _data/africaclassical.json
- _data/africamedieval.json
- _data/africamodern.json
- _data/asiaclassical.json
- _data/asiamedieval.json
- _data/asiamodern.json
- _data/europeclassical.json
- _data/europemedieval.json
- _data/europemodern.json
- _data/northamclassical.json
- _data/northammedieval.json
- _data/northammodern.json
- _data/oceaniaclassical.json
- _data/oceaniamedieval.json
- _data/oceaniamodern.json
- _data/southamclassical.json
- _data/southammedieval.json
- _data/southammodern.json

## Site pages and files (about page, hidden Articles page, meta descriptions, contact email, sitemap, llms.txt) (17)

- about.html
- africa.html
- articles.html
- asia.html
- contactus.html
- content.html
- development.html
- europe.html
- index.html
- license.html
- llms.txt
- northamerica.html
- oceania.html
- privacy.html
- sitemap.xml
- southamerica.html
- stem-curriculum.html

## Era and STEM pages (meta descriptions, Articles page hidden, link updates) (55)

- erafiles/africa/africaclassical.html
- erafiles/africa/africacolonial.html
- erafiles/africa/africamedieval.html
- erafiles/asia/asiaclassical.html
- erafiles/asia/asiacolonial.html
- erafiles/asia/asiamedieval.html
- erafiles/europe/europeclassical.html
- erafiles/europe/europecolonial.html
- erafiles/europe/europemedieval.html
- erafiles/northam/northamclassical.html
- erafiles/northam/northamcolonial.html
- erafiles/northam/northammedieval.html
- erafiles/oceania/oceaniaclassical.html
- erafiles/oceania/oceaniacolonial.html
- erafiles/oceania/oceaniamedieval.html
- erafiles/southam/southamclassical.html
- erafiles/southam/southamcolonial.html
- erafiles/southam/southammedieval.html
- stem/agriculture.html
- stem/architecture.html
- stem/assyria.html
- stem/athens.html
- stem/babylon.html
- stem/civilizationalcontact.html
- stem/culturallife.html
- stem/earlyjapan.html
- stem/economicprojects.html
- stem/industry.html
- stem/medievalegypt.html
- stem/medievalgreece.html
- stem/medievaliraq.html
- stem/minoancrete.html
- stem/moderngermany.html
- stem/modernjapan.html
- stem/politicallife.html
- stem/precolonialegypt.html
- stem/precolonialgreece.html
- stem/precolonialiraq.html
- stem/religiouslife.html
- stem/romanegypt.html
- stem/rome.html
- stem/scientificlife.html
- stem/sociallife.html
- stem/sparta.html
- stem/sumer.html
- stem/theabbasidcaliphate.html
- stem/theageofthesamurai.html
- stem/theislamicfinancialsystem.html
- stem/themiddlekingdomofegypt.html
- stem/thenewkingdomofegypt.html
- stem/theoldkingdomofegypt.html
- stem/therashiduncaliphate.html
- stem/thestudyofhistoryandcivilizations.html
- stem/theumayyadcaliphate.html
- stem/tokugawajapan.html

## New source icons (21 PNG favicons) (21)

- sourceicons/countrystudies.us.png
- sourceicons/dunbar1650.org.png
- sourceicons/eh.net.png
- sourceicons/exeter.ac.uk.png
- sourceicons/historyofparliament.com.png
- sourceicons/historyofwales.cymru.png
- sourceicons/historytoday.com.png
- sourceicons/hrp.org.uk.png
- sourceicons/lab.org.uk.png
- sourceicons/materialintelligencemag.org.png
- sourceicons/nli.ie.png
- sourceicons/nls.uk.png
- sourceicons/nts.org.uk.png
- sourceicons/parliament.uk.png
- sourceicons/peoplescollection.wales.png
- sourceicons/rmg.co.uk.png
- sourceicons/royal.uk.png
- sourceicons/rte.ie.png
- sourceicons/stgilescathedral.org.uk.png
- sourceicons/ucc.ie.png
- sourceicons/vam.ac.uk.png

## Notes

- Article text only sets `article`, `description`, `keywords` and appended sources. Hero images and other fields are untouched.
- Citation markers are written `[[n]]` in the data and rendered as superscript links to the numbered source list.
- Images: 993 new figures across the topics, 2 per topic where QA left two. Each is a flat JPEG of 960 px or less in `subtopics/<continent>/<era>/images/`, inserted by `article` figure blocks with a caption carrying artist, date, collection and licence. Hero `image` and `imagealt` are untouched.
- 103 images were removed after independent QA (modern-drawn maps, crosses, halos, exposed skin, gore, duplicates, one broken file). Many topics therefore have 1 image or none. See HELD-OUT-FOR-SAMY.md for the removed list and the borderline items that stayed in.
- Topics cite at most 8 sources. The build limit was raised from 6 to 8 for that.
