---
title: Technical Assignment 1
order: 8
part: Technical
---

<link rel="stylesheet" href="{{ '/assets/lib/storymapjs/css/storymap.css' | relative_url }}">​

 ​

<div id="storymap-ta1" style="width: 100%; height: 700px;"></div>​

 ​

<script src="{{ '/assets/lib/storymapjs/js/storymap-min.js' | relative_url }}"></script>​

<script>​

  var storymap = new KLStoryMap.StoryMap('storymap-ta1',​

    '{{ "/assets/published.json" | relative_url }}', {});​

  window.addEventListener('resize', function () { storymap.updateDisplay(); });​

</script>​
