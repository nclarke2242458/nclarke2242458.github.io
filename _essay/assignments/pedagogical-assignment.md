---
title: Pedagogical Assignment
order: 7
part: Teaching
---

# **StoryMapJS workshop lesson plan (90 minutes)**

1. **End Goal:** Class creates a 3-slide StoryMapJS map in Knight Lab's hosted editor, then embeds it on a CB-Essay page using the map's JSON file and StoryMapJS code stored in their GitHub repository.   
2. **Before Class Prep:**  
   1. A Gmail account  
   2. [storymap.knightlab.com](https://storymap.knightlab.com/)  
   3. Their CB-Essay repository open on [github.com](http://github.com)  
   4. The folder of practice data  
3. **Agenda:**  
   1. 5 min: Leading question and goals  
   2. 5 min: ArcGIS StoryMaps comparison and who Knight Lab is  
   3. 10 min: Example projects  
   4. 20 min: Build a story map (15 min for student practice)  
   5. 15 min: Method 1: standard embed  
   6. 30 min: Method 2: host in your own GitHub  
   7. 5 min: Challenges \+ wrap-up  
4. **Leading question and goals:** The goal is to add interactivity to our research websites using open-source tools. Many mapping projects use tools with a learning curve that often need a university subscription.  
5. **ArcGIS StoryMaps comparison and who Knight Lab is:** Then walk through the ArcGIS StoryMaps comparison. ArcGIS StoryMaps offers stories, briefings, frames, collections and themes, and it needs an ArcGIS account. Close the segment by introducing [Northwestern University Knight Lab](https://knightlab.northwestern.edu/about), a group of developers, students, and educators that makes open-source tools for media makers. Show the Storytelling Tools list on its [projects page](https://knightlab.northwestern.edu/projects/) and point out StoryMapJS.  
6. **Example projects:**   
   1. Describe Storymapjs's two modes: map slides for each place, and Gigapixel stories across one large image.  
      1. [Southern Literary Trail](https://www.georgiahumanities.org/southern-literary-trail-story-map/) (Georgia Humanities)  
      2. [Arya's Journey](https://storymap.knightlab.com/examples/aryas-journey/)  
      3. [Bosch Garden](https://storymap.knightlab.com/examples/bosch-garden/)  
7. **Build a story map:**   
   1. Everyone builds a map in the hosted editor:  
      1. Sign in at storymap.knightlab.com with a Google account and make a new story map with a short title.  
      2. Set Options \> Map Type.  
      3. Fill in the title slide.  
      4. Add 3 place slides, each with a location, headline and body text.  
      5. Add at least one image by URL.  
      6. Save, then click Publish Changes.  
8. **Method 1: standard embed**  
   1. Click Publish Changes in the top bar.​  
   2. Click Share.​  
   3. Set Width to 100% and Height to 700.​  
   4. Copy the Embed code. ​  
   5. On github.com, open the repo, then \_essay \> assignments \> technical-assignment-1.md, and click the pencil icon.  
   6. Below the second \---, leave one blank line and paste the embed code.  
   7. Commit, so GitHub Pages rebuilds the site.  
9. **Method 2: host in your own GitHub**  
   1. The map's data file and the StoryMapJS code live in the participant's repository, so the map keeps working if Knight Lab's service is down. Go slowly.  
      1. Download the map data:  
         1) In the editor, click Publish Changes, then Share, and copy the link. Paste it into the address bar, change index.html at the end to published.json, and press Enter. Save the page as published.json (Ctrl+S or Cmd+S).  
      2. Upload the data file:  
         1) In the repo, open assets, click Add file \> Upload files, drag in published.json, and commit.  
      3. Download the StoryMapJS code:  
         1) Make a storymapjs folder with js, css, css/icons and css/fonts inside, and save each file from https\://cdn.knightlab.com/libs/storymapjs/latest/ into the matching folder:  
            1) js/storymap-min.js  
            2) css/storymap.css  
            3) css/icons/: vco-icons.eot, vco-icons.ttf, vco-icons.woff, vco-icons.svg, emoji.png, emoji@2x.png  
            4) css/fonts/font.emoji.css  
      4. Upload the code folder:  
         1) In the repo, open assets \> lib, click Add file \> Upload files, drag in the whole storymapjs folder, and commit.  
      5. Edit technical-assignment-1.md and add the map code.  
      6. Commit, wait for the green check  
      7. Optional, for anyone who finishes early:   
         1) Images added by URL still load from other sites. Download each image into the repo's objects folder and replace its "url" in published.json with the new path, such as /objects/printer.jpg. Do the same for any custom marker "icon".  
10. **Anticipated challenges:**  
    1. Coordinates typed without the space in lat:\#\#\# lon:\#\#\#  
    2. Image URLs that do not end in an image extension
