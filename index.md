---
layout: default
title: "Vibe Code Bible"
---

# Vibe Code Bible

AI-assisted coding, vibe coding, agentic engineering 분야의 가장 중요한 글들을 원문 그대로 아카이빙합니다.

---

## Articles

{% assign sorted_posts = site.posts | sort: 'date' | reverse %}
<ul class="article-list">
{% for post in sorted_posts %}
  <li class="article-list-item">
    <div class="article-list-meta">
      <span class="article-source">{{ post.source }}</span>
      <span>{{ post.date | date: '%Y-%m-%d' }}</span>
    </div>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    {% if post.subtitle %}
    <p class="article-list-excerpt">{{ post.subtitle }}</p>
    {% endif %}
  </li>
{% endfor %}
</ul>

---

## About

이 저장소는 원저자의 동의 하에 공개된 글들을 교육 및 참고 목적으로 아카이빙합니다. 모든 저작권은 원저자에게 있습니다.

각 글 하단에 원문 링크가 명시되어 있습니다.
