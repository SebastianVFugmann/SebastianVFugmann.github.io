---
layout: single
title: "Projects"
permalink: /projects/
author_profile: false
classes: wide
---
{%- assign featured = site.projects | where_exp: "p", "p.featured == true" | sort: "date" | reverse -%}
{%- assign others = site.projects | where_exp: "p", "p.featured != true" | sort: "date" | reverse -%}
{%- assign projects = featured | concat: others -%}
{%- assign types = site.projects | map: "context" | compact | uniq | sort -%}
{%- assign topics = site.projects | map: "topics" | compact | uniq | sort -%}

{% if projects.size == 0 %}
<p>No projects published yet.</p>
{% else %}
<div class="proj">
  <div class="proj-controls" id="proj-controls" hidden>
    <input type="search" id="proj-search" placeholder="Search title, topic or language" aria-label="Search projects">

    <div class="proj-filter" data-group="type">
      <span class="proj-filter__label">Type</span>
      <button type="button" data-value="" aria-pressed="true">All</button>
      {% for type in types %}<button type="button" data-value="{{ type | downcase | escape }}" aria-pressed="false">{{ type | capitalize }}</button>{% endfor %}
    </div>

    <div class="proj-filter" data-group="topic">
      <span class="proj-filter__label">Topic</span>
      <button type="button" data-value="" aria-pressed="true">All</button>
      {% for topic in topics %}<button type="button" data-value="{{ topic | downcase | escape }}" aria-pressed="false">{{ topic }}</button>{% endfor %}
    </div>

    <p class="proj-count" id="proj-count" aria-live="polite"></p>
  </div>

  <ul class="proj-list">
    {% for p in projects %}
      {%- assign posts = site.posts | where_exp: "post", "post.related contains p.slug" -%}
      {%- assign topic_text = p.topics | join: "|" -%}
      {%- assign skill_text = p.skills | join: " " -%}
      <li class="proj-card"
          data-type="{{ p.context | downcase | escape }}"
          data-topic="|{{ topic_text | downcase | escape }}|"
          data-search="{{ p.title | append: ' ' | append: p.summary | append: ' ' | append: topic_text | append: ' ' | append: skill_text | append: ' ' | append: p.organization | downcase | escape }}">
        <p class="proj-meta">{{ p.context }}{% if p.organization %} · {{ p.organization }}{% endif %} · {{ p.date | date: "%Y" }}{% if p.featured %} · featured{% endif %}</p>
        <h2 class="proj-title"><a href="{{ p.url | relative_url }}">{{ p.title }}</a></h2>
        <p class="proj-summary">{{ p.summary }}</p>
        <ul class="proj-chips">
          {% for skill in p.skills %}<li>{{ skill }}</li>{% endfor %}
        </ul>
        <p class="proj-links">
          {% if p.demo_url and p.demo_url != "" %}<a href="{{ p.demo_url }}">Demo</a>{% endif %}
          {% if p.repo_url and p.repo_url != "" %}<a href="{{ p.repo_url }}">Code</a>{% endif %}
          {% if posts.size > 0 %}<span>{{ posts.size }} {% if posts.size == 1 %}post{% else %}posts{% endif %}</span>{% endif %}
        </p>
      </li>
    {% endfor %}
  </ul>
  <p id="proj-empty" hidden>No projects match. Try another search or filter.</p>
</div>

<script>
(function () {
  var controls = document.getElementById('proj-controls');
  var search = document.getElementById('proj-search');
  var cards = Array.prototype.slice.call(document.querySelectorAll('.proj-card'));
  var selected = { type: '', topic: '' };

  function apply() {
    var words = search.value.toLowerCase().split(/\s+/).filter(Boolean);
    var shown = 0;
    cards.forEach(function (card) {
      var match =
        (!selected.type || card.dataset.type === selected.type) &&
        (!selected.topic || card.dataset.topic.indexOf('|' + selected.topic + '|') !== -1) &&
        words.every(function (w) { return card.dataset.search.indexOf(w) !== -1; });
      card.hidden = !match;
      if (match) shown++;
    });
    document.getElementById('proj-count').textContent = shown + ' of ' + cards.length + ' shown';
    document.getElementById('proj-empty').hidden = shown !== 0;
  }

  controls.addEventListener('click', function (e) {
    var button = e.target.closest('button[data-value]');
    if (!button) return;
    var group = button.parentNode;
    selected[group.dataset.group] = button.dataset.value;
    group.querySelectorAll('button').forEach(function (b) {
      b.setAttribute('aria-pressed', String(b === button));
    });
    apply();
  });
  search.addEventListener('input', apply);

  controls.hidden = false;
  apply();
})();
</script>
{% endif %}
