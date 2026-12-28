---
layout: post
title: "Courses I Took @ UW-Madison"
date: 2026-02-01
---

{%- comment -%}
  Course list and reviews live in _data/courses.yml.
  Add a course there; this page and its table of contents update automatically.
{%- endcomment -%}

<div class="course-toc-wrapper">
  <button class="toc-nav-btn" id="toc-prev">[prev]</button>
  <div class="course-toc-track">
    <div class="course-toc-inner">
      {%- for sem in site.data.courses %}
      <div class="course-toc-col">
        <a class="semester-label" href="#{{ sem.id }}">{{ sem.semester }}</a>
        <ul>
          {%- for c in sem.courses %}
          <li>{% if c.review %}<a href="#{{ c.id }}">{{ c.code }} — {{ c.name }}</a>{% else %}{{ c.code }} — {{ c.name }}{% endif %}</li>
          {%- endfor %}
        </ul>
      </div>
      {%- endfor %}
    </div>
  </div>
  <button class="toc-nav-btn" id="toc-next">[next]</button>
</div>

<script>
(function () {
  var inner = document.querySelector('.course-toc-inner');
  var track = document.querySelector('.course-toc-track');
  var prevBtn = document.getElementById('toc-prev');
  var nextBtn = document.getElementById('toc-next');
  var cols = inner.querySelectorAll('.course-toc-col');
  var current = 0;
  var GAP = 24;

  function colWidth() {
    return cols[0].offsetWidth + GAP;
  }

  function visibleCount() {
    return Math.max(1, Math.floor((track.offsetWidth + GAP) / colWidth()));
  }

  function maxIndex() {
    return Math.max(0, cols.length - visibleCount());
  }

  function refresh() {
    current = Math.min(current, maxIndex());
    inner.style.transform = 'translateX(-' + (current * colWidth()) + 'px)';
    var overflow = cols.length > visibleCount();
    prevBtn.style.visibility = overflow && current > 0 ? 'visible' : 'hidden';
    nextBtn.style.visibility = overflow && current < maxIndex() ? 'visible' : 'hidden';
  }

  prevBtn.addEventListener('click', function () { if (current > 0) { current--; refresh(); } });
  nextBtn.addEventListener('click', function () { if (current < maxIndex()) { current++; refresh(); } });
  window.addEventListener('resize', refresh);
  refresh();
})();
</script>

{% for sem in site.data.courses %}
<h2 class="semester-heading" id="{{ sem.id }}">{{ sem.semester }}</h2>
{%- for c in sem.courses %}{% if c.review %}
<div class="course-card" id="{{ c.id }}">
  <h3>{{ c.code }} — {{ c.name }}</h3>
  {%- if c.image %}
  <a class="course-card-img" href="{{ c.image | relative_url }}" title="View full image">
    <img src="{{ c.image | relative_url }}" alt="{{ c.code }}" loading="lazy">
  </a>
  {%- endif %}
  <div class="course-card-body">
    {{ c.review | markdownify }}
  </div>
</div>
{%- endif %}{% endfor %}
{% endfor %}
