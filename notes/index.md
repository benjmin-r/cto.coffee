---
layout: layout
title: Notes
summary: Short notes on humans in tech. They also appear in the writing list and its feed.
---
## Notes

Short notes. They also show up in [Writing](/writing) and in its [feed](/writing-feed.xml).

{% if collections.notes.size == 0 %}
No notes yet.
{% else %}
{% include post-list.html posts_list=collections.notes %}
{% endif %}
