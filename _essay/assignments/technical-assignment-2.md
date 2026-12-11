---
title: Technical Assignment 2
order: 9
part: Technical
---

<link rel="stylesheet" href="{{ '/assets/lib/storymapjs/css/storymap.css' | relative_url }}">
 
<div id="storymap-ta1" style="width: 100%; height: 700px;"></div>
 
<script src="{{ '/assets/lib/storymapjs/js/storymap-min.js' | relative_url }}"></script>
<script>
  var storymap = new KLStoryMap.StoryMap('storymap-ta1',
    '{{ "/assets/published.json" | relative_url }}', {});
  window.addEventListener('resize', function () { storymap.updateDisplay(); });
</script>


# General Reflection

My group led a workshop on StoryMapJS. We first thought about doing something with ArcGIS, but I wanted to teach a tool that is open source and that we can still use after we graduate. I finish my MA in May, and unless I get into a PhD program, I will lose my university resources soon after. Because of that, I care a lot about keeping my portfolio. As an English student I'm lucky here, since preserving my work is easier for me than it would be for a historian or an architecture student. After leading the workshop, I think StoryMapJS is a helpful and easy-to-use website. Would I use it for mapping in my own work? I'm not sure. I don't yet see how mapping fits into my research. Still, I find it an interesting way to present. If you are talking about locations, or about how ideas or objects spread, StoryMapJS could be a good framework. I've said this more than once in these reflections, but I think it could work well for a longer keynote or a conference presentation, because it already works like a set of slides. In full-screen mode, if you are speaking from a written script, the map adds an interactive layer: you can jump between locations, and your videos, audio, and images are all set up in advance. It is a way to present ideas that goes beyond embedding a map in a website. As for embedding, our class is clearly new to GitHub, and none of us really knows how to curate a site yet. I relied on my neighbor, a computer science major who codes in Python, while I described what I wanted the page to look like. Even so, this is one of the easiest ways I've found to take something made in another program and put it on a site. It felt a lot like adding Voyant: you mostly copy and paste. What I'm taking away is that mapping visualizations have a lot of potential, but StoryMapJS is not a replacement for ArcGIS. It also may not be able to hold everything a complex PhD portfolio would need to show.

# Workshop Reflection
Getting the project off the ground was hard. My group members were often unavailable to meet, and one member regularly left meetings early for other obligations, so they missed our discussions about changes to the workshop and its goals. As someone who teaches while taking a full course load, I understand that our attention is often elsewhere. Still, my grade depended on this too, and we had to work around that. In the end, everything came together. 

With all that, I was pleased with how we led the workshop, and I think we got a lot done. The feedback showed there was some doubt about whether we could get through all of our slides in the time we had. Sharing the PowerPoints ahead of time helped. As I walked around the room, I could see people at different points, and some had skipped ahead. That's fine. If they could get there without the step-by-step, our instructions were easy enough to follow, and I'll give us some credit for that.

One thing I should have planned for is that information should always be in two places at once. People couldn't copy the final code off the slide because I hadn't given them editing permissions. I'll account for that next time. Overall, though, the workshop did what I wanted. It gave people enough time to play with the software and understand it. I dislike sessions that are called workshops but are really lectures, where we watch someone go through the material and never get to try it ourselves.

The plan was for me to run the computer while the group members who weren't presenting walked around the room. Because we were down a person, I had to walk around too. That was fine, but I had wanted time to go through some steps in more detail.

If I did this again, I would spend much more time on the example projects. Showing people what the technology can do motivates them more than free play does. By the time people reach free play, they haven't imagined anything for themselves yet because they don't know what's possible. More time with the examples would have been the better move.

I also wanted the workshop to model open-source practice by linking to every source we pulled from. If something breaks one day, for example if someone copies their folders over to build a new project and it doesn't work, they can go back to those links and check whether anything has changed, moved, or gone down. I know working from the links was a pain, and my group members told me to just export everything. I did export everything as a backup, but I wanted to show people where our materials came from, and I'm not sure that came across. Next time I would explain both options up front: people can copy and paste the folder we sent them, and if they need it later, the links are in the PowerPoint. That would have been clearer, and it would have saved time.
