---
layout: single
title: "Career Timeline"
permalink: /career/
author_profile: true
classes: wide
---

<div class="gitlog">

  {% comment %}
    Career summary, worked out at build time like the row durations below.
    Experience is the union of the position ranges in whole months (first and
    last month included): walking the jobs oldest first, only months after the
    last one already counted are added, so overlaps are never counted twice.
    Open-ended jobs run to the build date; months in the future are not counted.
  {% endcomment %}
  {% assign now_year = site.time | date: '%Y' | plus: 0 %}
  {% assign now_month = site.time | date: '%-m' | plus: 0 %}
  {% assign now_index = now_year | times: 12 | plus: now_month %}
  {% assign exp_months = 0 %}
  {% assign counted_to = 0 %}
  {% assign employer_count = 0 %}
  {% assign employers_seen = '|' %}
  {% assign jobs_oldest_first = site.positions | sort: 'date' %}
  {% for job in jobs_oldest_first %}
    {% assign m = job.date | date: '%-m' | plus: 0 %}
    {% assign from = job.date | date: '%Y' | times: 12 | plus: m %}
    {% if from > now_index %}{% continue %}{% endif %}
    {% assign to = now_index %}
    {% if job.end_date %}
      {% assign m = job.end_date | date: '%-m' | plus: 0 %}
      {% assign to = job.end_date | date: '%Y' | times: 12 | plus: m %}
      {% if to > now_index %}{% assign to = now_index %}{% endif %}
    {% endif %}
    {% if from <= counted_to %}{% assign from = counted_to | plus: 1 %}{% endif %}
    {% if to >= from %}
      {% assign exp_months = to | minus: from | plus: 1 | plus: exp_months %}
      {% assign counted_to = to %}
    {% endif %}

    {% assign employer = job.company | strip | downcase %}
    {% assign employer_key = '|' | append: employer | append: '|' %}
    {% unless employer == '' or employers_seen contains employer_key %}
      {% assign employers_seen = employers_seen | append: employer | append: '|' %}
      {% assign employer_count = employer_count | plus: 1 %}
    {% endunless %}
  {% endfor %}

  {% comment %} Whole years, rounded down; months only while under a year. {% endcomment %}
  {% assign exp_years = exp_months | divided_by: 12 %}
  {% if exp_years > 1 %}
    {% assign exp_text = exp_years | append: ' yrs' %}
  {% elsif exp_years == 1 %}
    {% assign exp_text = '1 yr' %}
  {% elsif exp_months > 1 %}
    {% assign exp_text = exp_months | append: ' mos' %}
  {% else %}
    {% assign exp_text = '1 mo' %}
  {% endif %}
  {% assign degree_count = site.education.size %}
  {% assign cert_count = site.certifications.size %}
  {% assign stat_total = exp_months | plus: employer_count | plus: degree_count | plus: cert_count %}

  <div class="gitlog-header">
    <p class="gitlog-branch"><span class="prompt">$</span> git log --graph --all</p>
    {% if stat_total > 0 %}
      <ul class="gitlog-stats" aria-label="Career summary">
        {% if exp_months > 0 %}<li><strong>{{ exp_text }}</strong>{{ ' experience' }}</li>{% endif %}
        {% if employer_count > 0 %}<li><strong>{{ employer_count }}</strong>{{ ' employer' }}{% if employer_count > 1 %}s{% endif %}</li>{% endif %}
        {% if degree_count > 0 %}<li><strong>{{ degree_count }}</strong>{{ ' degree' }}{% if degree_count > 1 %}s{% endif %}</li>{% endif %}
        {% if cert_count > 0 %}<li><strong>{{ cert_count }}</strong>{{ ' certification' }}{% if cert_count > 1 %}s{% endif %}</li>{% endif %}
      </ul>
    {% endif %}
    <div class="gitlog-legend">
      {% comment %} A plain legend without JS; the script turns these badges into filter buttons. {% endcomment %}
      <span class="gitlog-types">
        <span class="gl-badge gl-badge--position">position</span>
        <span class="gl-badge gl-badge--education">education</span>
        <span class="gl-badge gl-badge--project">project</span>
        <span class="gl-badge gl-badge--certification">certification</span>
      </span>
      <span class="legend-note">One coloured line per role, degree or project. Select a row for details.</span>
    </div>
  </div>

  {% assign all_items = site.positions | concat: site.certifications | concat: site.projects | concat: site.education | sort: 'date' | reverse %}

  {% if all_items.size == 0 %}
    <p class="gitlog-empty">// nothing committed yet — check back soon</p>
  {% else %}
    <div class="gitlog-body" id="gitlog-body">
      <svg class="gitlog-svg" id="gitlog-svg" aria-hidden="true"></svg>
      <ol class="gitlog-rail" id="gitlog-rail" aria-label="Career timeline, newest first">
        {% for item in all_items %}
          {% assign start_epoch = item.date | date: '%s' %}
          {% assign month_key = item.date | date: '%Y-%m' %}
          {% assign end_epoch = '' %}
          {% if item.end_date %}{% assign end_epoch = item.end_date | date: '%s' %}{% endif %}

          {% comment %} Organisation and tag list live under different keys per type. {% endcomment %}
          {% if item.type == 'position' %}
            {% assign org = item.company %}
            {% assign item_tags = item.tags %}
          {% elsif item.type == 'education' %}
            {% assign org = item.institution %}
            {% assign item_tags = item.tags %}
          {% else %}
            {% assign org = item.organization %}
            {% assign item_tags = item.skills %}
          {% endif %}

          {% comment %} One-line summary: the optional `summary` front matter field, otherwise the first paragraph of the page. {% endcomment %}
          {% if item.summary and item.summary != '' %}
            {% assign summary_text = item.summary %}
          {% else %}
            {% assign summary_text = item.content | split: '</p>' | first | strip_html | strip_newlines | truncatewords: 28 %}
          {% endif %}

          {% comment %} Length of a position or degree, worked out at build time (an open-ended one runs to the build date). {% endcomment %}
          {% assign duration = '' %}
          {% if item.type == 'position' or item.type == 'education' %}
            {% assign sy = item.date | date: '%Y' | plus: 0 %}
            {% assign sm = item.date | date: '%-m' | plus: 0 %}
            {% if item.end_date %}
              {% assign ey = item.end_date | date: '%Y' | plus: 0 %}
              {% assign em = item.end_date | date: '%-m' | plus: 0 %}
            {% else %}
              {% assign ey = site.time | date: '%Y' | plus: 0 %}
              {% assign em = site.time | date: '%-m' | plus: 0 %}
            {% endif %}
            {% assign total_months = ey | minus: sy | times: 12 | plus: em | minus: sm | plus: 1 %}
            {% assign yrs = total_months | divided_by: 12 %}
            {% assign mos = total_months | modulo: 12 %}
            {% assign yrs_text = '' %}
            {% assign mos_text = '' %}
            {% if yrs == 1 %}{% assign yrs_text = '1 yr' %}{% elsif yrs > 1 %}{% assign yrs_text = yrs | append: ' yrs' %}{% endif %}
            {% if mos == 1 %}{% assign mos_text = '1 mo' %}{% elsif mos > 1 %}{% assign mos_text = mos | append: ' mos' %}{% endif %}
            {% assign duration = yrs_text | append: ' ' | append: mos_text | strip %}
          {% endif %}

          {% comment %} File name without extension: what `during` refers to. {% endcomment %}
          {% assign file_slug = item.relative_path | split: '/' | last | replace: '.markdown', '' | replace: '.md', '' %}

          <li class="gl-row" data-type="{{ item.type }}" data-start="{{ start_epoch }}" data-end="{{ end_epoch }}" data-month="{{ month_key }}" data-slug="{{ file_slug | escape }}"{% if item.during %} data-during="{{ item.during | strip | escape }}"{% endif %}{% if item.type == 'position' %} data-company="{{ item.company | escape }}"{% endif %}{% if item_tags %} data-skills="{{ item_tags | join: '|' | escape }}"{% endif %}>
            <div class="gl-when">
              <span class="gl-badge gl-badge--{{ item.type }}">{{ item.type }}</span>
              <span class="gl-date">{{ item.date | date: "%b %Y" }}{% if item.type == 'position' or item.type == 'education' %} – {% if item.end_date %}{{ item.end_date | date: "%b %Y" }}{% else %}present{% endif %}{% endif %}</span>
              {% if duration != '' %}<span class="gl-dur">{{ duration }}</span>{% endif %}
              <span class="gl-match">&#10003; match</span>
            </div>
            <div class="gl-main">
              <p class="gl-title"><a class="gl-link" href="{{ item.url | relative_url }}">{{ item.title }}</a></p>
              {% if org %}<p class="gl-org">{{ org }}</p>{% endif %}
              {% if summary_text != '' %}<p class="gl-summary">{{ summary_text }}</p>{% endif %}
            </div>
            <div class="gl-tags">
              {% if item_tags %}
                {% comment %} Plain text without JS; the script turns these into buttons. Wide screens show 3 tags plus "+N"; phones show 2 tags plus their own "+N". All tags are searchable through data-skills on the row. {% endcomment %}
                {% for tag in item_tags limit: 3 %}<span class="gl-tag{% if forloop.index == 3 %} gl-tag--3rd{% endif %}">{{ tag }}</span>{% endfor %}
                {% if item_tags.size > 3 %}{% assign extra_tags = item_tags.size | minus: 3 %}<span class="gl-tag gl-tag--more gl-tag--wide">+{{ extra_tags }}</span>{% endif %}
                {% if item_tags.size > 2 %}{% assign extra_tags_sm = item_tags.size | minus: 2 %}<span class="gl-tag gl-tag--more gl-tag--narrow">+{{ extra_tags_sm }}</span>{% endif %}
              {% endif %}
            </div>
            <span class="gl-chevron" aria-hidden="true">&rsaquo;</span>
          </li>
        {% endfor %}
      </ol>
    </div>
  {% endif %}
</div>

<script>
document.addEventListener('DOMContentLoaded', function () {
  var body = document.getElementById('gitlog-body');
  var rail = document.getElementById('gitlog-rail');
  var svg = document.getElementById('gitlog-svg');
  if (!body || !rail || !svg) return;

  var INK = '#14171A';
  // Branch colours rotate. They are chosen to stay clear of the fixed type-badge
  // hues (blue / violet / amber / grey) and to keep >= 3:1 contrast on white.
  // Add more hex values here any time; everything reads from this one array.
  var PALETTE = ['#059669', '#E11D48', '#EA580C', '#4D7C0F', '#DB2777', '#0F766E'];

  var DOT = 6;                       // commit dot radius
  var RADIUS = 12;                   // corner radius of branch-out / merge curves
  var REACH = DOT + RADIUS * 2 + 4;  // a curve starts/ends this far from its outermost dot
  var LINE = 2.5;                    // branch line width
  var MAIN_X = 14;                   // x of the main line
  var STEP = 18;                     // lane spacing (shrinks on narrow screens)
  var MERGE_GAP = 60 * 86400;        // same-company roles <= 60 days apart share a branch
  var MONO = '"JetBrains Mono", "SF Mono", Menlo, Consolas, monospace';

  function ns(tag) { return document.createElementNS('http://www.w3.org/2000/svg', tag); }

  // ---- 1. Identity: which rows belong to ONE branch (explicit keys, never overlap) ----
  function buildGroups(rows) {
    var info = rows.map(function (r, i) {
      var e = r.dataset.end;
      return { i: i, type: r.dataset.type, start: +r.dataset.start, end: e === '' ? null : +e,
               company: r.dataset.company, month: r.dataset.month, slug: r.dataset.slug,
               during: r.dataset.during || '', host: null };
    });
    var groups = [];

    // Optional `during` front matter: a certificate or project becomes a commit on
    // that position's branch. Ignored unless the value is a position's file name and
    // the entry's date falls within that job.
    var positions = Object.create(null);
    info.forEach(function (o) { if (o.type === 'position') positions[o.slug] = o; });
    info.forEach(function (o) {
      if (o.type !== 'certification' && o.type !== 'project') return;
      var p = positions[o.during];
      if (p && o.start >= p.start && (p.end === null || o.start <= p.end)) o.host = p;
    });

    // Positions: same company, and the next role starts within MERGE_GAP of the
    // previous one's end. Rows in between (another job, a certificate) don't matter.
    info.filter(function (o) { return o.type === 'position'; })
      .sort(function (a, b) { return a.start - b.start; })
      .forEach(function (p) {
        var g = groups.filter(function (g) {
          return g.kind === 'position' && g.company === p.company && !g.open && p.start - g.endE <= MERGE_GAP;
        })[0];
        if (g) {
          g.rows.push(p.i);
          if (p.end === null) g.open = true; else g.endE = Math.max(g.endE, p.end);
        } else {
          groups.push({ kind: 'position', company: p.company, rows: [p.i], base: p.i, open: p.end === null, endE: p.end || 0 });
        }
      });

    // Projects: consecutive rows from the same month share a branch.
    var lastProject = null;
    info.filter(function (o) { return o.type === 'project' && !o.host; }).forEach(function (o) {
      if (lastProject && lastProject.month === o.month) lastProject.rows.push(o.i);
      else { lastProject = { kind: 'project', month: o.month, rows: [o.i], base: o.i, open: false, endE: null }; groups.push(lastProject); }
    });

    // Education: one branch per entry.
    info.filter(function (o) { return o.type === 'education'; }).forEach(function (o) {
      groups.push({ kind: 'education', rows: [o.i], base: o.i, open: o.end === null, endE: o.end });
    });

    // `during` rows join the branch their position is on.
    info.forEach(function (o) {
      if (!o.host) return;
      groups.forEach(function (g) {
        if (g.rows.indexOf(o.host.i) >= 0) g.rows.push(o.i);
      });
    });

    groups.forEach(function (g) {
      g.rows.sort(function (a, b) { return a - b; });
      var first = g.rows[0];
      g.last = g.rows[g.rows.length - 1];
      g.top = first;
      // A closed branch merges back just above the first row that started before
      // it ended, so it visibly spans everything that ran in parallel.
      if (!g.open && g.endE) {
        for (var k = 0; k <= first; k++) { if (info[k].start <= g.endE) { g.top = k; break; } }
      }
      g.allocTop = g.open ? -1 : g.top;   // open branches reach HEAD at the very top
    });
    return groups.sort(function (a, b) { return a.allocTop - b.allocTop || a.last - b.last; });
  }

  // ---- 2. Lanes: first lane that is free for the group's whole vertical span ----
  function firstFree(lanes, g) {
    var k = 0;
    for (; k < lanes.length; k++) {
      if (lanes[k].every(function (o) { return o.last < g.allocTop || g.last < o.top; })) break;
    }
    return k;
  }

  // Every row, newest first. The type filter hides some with .is-hidden.
  var rowsAll = Array.prototype.slice.call(rail.querySelectorAll('.gl-row'));

  // A branch keeps the colour it has in the unfiltered graph, so filtering never
  // repaints the lines that stay.
  buildGroups(rowsAll).forEach(function (g, idx) {
    g.rows.forEach(function (i) { rowsAll[i]._color = PALETTE[idx % PALETTE.length]; });
  });

  function shownRows() {
    return rowsAll.filter(function (r) { return !r.classList.contains('is-hidden'); });
  }

  function draw() {
    // Everything below works on the visible rows only, so row indices, branches,
    // lanes and spans are re-based. Hidden rows have no box and are never measured.
    var rows = shownRows();
    if (!rows.length) {
      while (svg.firstChild) svg.removeChild(svg.firstChild);
      svg.setAttribute('height', 0);
      return;
    }

    var groups = buildGroups(rows);
    var lanes = [];
    groups.forEach(function (g, idx) {
      var k = firstFree(lanes, g);
      if (k === lanes.length) lanes.push([]);
      lanes[k].push({ top: g.allocTop, last: g.last });
      g.lane = k;
      g.color = rows[g.base]._color;
      g.rows.forEach(function (i) {
        rows[i].dataset.g = idx;
        rows[i].style.setProperty('--c', g.color);
      });
    });
    var inGroup = {};
    groups.forEach(function (g) { g.rows.forEach(function (i) { inGroup[i] = true; }); });
    rows.forEach(function (r, i) {
      if (inGroup[i]) return;               // certificates: a dot on the main line
      r.dataset.g = 'main';
      r.style.setProperty('--c', INK);
    });

    // Reserve a strip on the left for the graph. The lane step shrinks on narrow
    // screens so the strip never takes more than about a third of the width.
    var width = body.clientWidth;
    var maxStrip = Math.min(140, width * 0.34);
    var step = Math.max(10, Math.min(STEP, (maxStrip - MAIN_X - 20) / Math.max(1, lanes.length)));
    rail.style.paddingLeft = Math.round(MAIN_X + step * lanes.length + 20) + 'px';

    // Measure after the padding is set, because it changes how the text wraps.
    var firstH = rows[0].getBoundingClientRect().height;
    var lastH = rows[rows.length - 1].getBoundingClientRect().height;
    rail.style.paddingTop = Math.max(40, Math.ceil(REACH - firstH / 2 + 8)) + 'px';
    rail.style.paddingBottom = Math.max(24, Math.ceil(REACH - lastH / 2 + 12)) + 'px';

    var railRect = rail.getBoundingClientRect();
    var height = rail.offsetHeight;
    svg.setAttribute('width', width);
    svg.setAttribute('height', height);
    svg.setAttribute('viewBox', '0 0 ' + width + ' ' + height);
    while (svg.firstChild) svg.removeChild(svg.firstChild);

    // Each commit dot sits level with its row's title (first line), like the
    // message line in a git log, however tall the row is.
    var anchors = rows.map(function (r) {
      var title = r.querySelector('.gl-title');
      var b = title.getBoundingClientRect();
      var lh = parseFloat(window.getComputedStyle(title).lineHeight) || b.height;
      return (b.top - railRect.top) + Math.min(lh, b.height) / 2;
    });

    function tag(el, g) { el.setAttribute('data-g', g); svg.appendChild(el); }
    function line(x1, y1, x2, y2, color, w, dashed, g) {
      var l = ns('line');
      l.setAttribute('x1', x1); l.setAttribute('y1', y1); l.setAttribute('x2', x2); l.setAttribute('y2', y2);
      l.setAttribute('stroke', color); l.setAttribute('stroke-width', w);
      if (dashed) l.setAttribute('stroke-dasharray', '4,4');
      tag(l, g);
    }
    function dot(x, y, color, g) {
      var c = ns('circle');
      c.setAttribute('cx', x); c.setAttribute('cy', y); c.setAttribute('r', DOT);
      c.setAttribute('fill', color); c.setAttribute('stroke', '#fff'); c.setAttribute('stroke-width', 2);
      tag(c, g);
    }
    function tagMark(x, y) {
      var a = 6.25, h = 6, c = 2.5, neck = x + 0.5;   // half width, half height, corner radius (centre line of a 1.5 stroke)
      var l = x - a, t = y - h, b = y + h;
      var g = ns('g');
      g.setAttribute('class', 'gl-certtag');
      var body = ns('path');
      body.setAttribute('d', 'M ' + (l + c) + ' ' + t + ' L ' + neck + ' ' + t + ' L ' + (x + a) + ' ' + y +
        ' L ' + neck + ' ' + b + ' L ' + (l + c) + ' ' + b + ' Q ' + l + ' ' + b + ' ' + l + ' ' + (b - c) +
        ' L ' + l + ' ' + (t + c) + ' Q ' + l + ' ' + t + ' ' + (l + c) + ' ' + t + ' Z');
      g.appendChild(body);
      var hole = ns('circle');
      hole.setAttribute("cx", x - 2); hole.setAttribute("cy", y); hole.setAttribute("r", 1.6);
      g.appendChild(hole);
      tag(g, 'main');
    }
    function path(d, color, g) {
      var p = ns('path');
      p.setAttribute('d', d); p.setAttribute('stroke', color); p.setAttribute('stroke-width', LINE); p.setAttribute('fill', 'none');
      tag(p, g);
    }
    function headPill(x, color, g) {
      var w = 36, h = 16;
      var r = ns('rect');
      r.setAttribute('x', x - w / 2); r.setAttribute('y', 2); r.setAttribute('width', w); r.setAttribute('height', h);
      r.setAttribute('rx', 8); r.setAttribute('fill', color);
      tag(r, g);
      var t = ns('text');
      t.setAttribute('x', x); t.setAttribute('y', 2 + h / 2 + 3.2); t.setAttribute('text-anchor', 'middle');
      t.setAttribute('font-size', 9); t.setAttribute('font-weight', 700); t.setAttribute('fill', '#fff');
      t.setAttribute('font-family', MONO);
      t.textContent = 'HEAD';
      tag(t, g);
    }

    line(MAIN_X, 0, MAIN_X, height, INK, 3, false, 'main');

    var headGroup = -1;
    groups.forEach(function (g, idx) {
      if (g.open && (headGroup < 0 || g.rows[0] < groups[headGroup].rows[0])) headGroup = idx;
    });

    groups.forEach(function (g, idx) {
      var x = MAIN_X + step * (g.lane + 1);
      var bottomY = anchors[g.last] + REACH;
      var topY = anchors[g.top] - REACH;
      var r = RADIUS;
      var curveIn = 'M ' + MAIN_X + ' ' + bottomY +
        ' C ' + MAIN_X + ' ' + (bottomY - r) + ', ' + x + ' ' + (bottomY - r) + ', ' + x + ' ' + (bottomY - 2 * r);
      if (g.open) {
        // Solid up to the newest commit, dashed from there to HEAD.
        var newest = anchors[g.rows[0]];
        path(curveIn + ' L ' + x + ' ' + newest, g.color, idx);
        line(x, newest, x, idx === headGroup ? 18 : 0, g.color, LINE, true, idx);
        if (idx === headGroup) headPill(x, g.color, idx);
      } else {
        path(curveIn + ' L ' + x + ' ' + (topY + 2 * r) +
          ' C ' + x + ' ' + (topY + r) + ', ' + MAIN_X + ' ' + (topY + r) + ', ' + MAIN_X + ' ' + topY, g.color, idx);
      }
      g.rows.forEach(function (i) { dot(x, anchors[i], g.color, idx); });
    });

    // Certificates are tags on the main line: a small label pointing toward the row.
    // The outer size stays inside the old dot's footprint (MAIN_X +/- 7), so the
    // strip needs no extra width. Colours come from CSS (.gl-certtag), which uses
    // the same variables as the certification badge.
    rows.forEach(function (r, i) {
      if (!inGroup[i]) tagMark(MAIN_X, anchors[i]);
    });
  }

  // Hovering or focusing a row dims every other branch, so it is obvious which
  // line belongs to which entry. Handlers are attached once; draw() re-tags the SVG.
  function focusBranch(g) {
    Array.prototype.forEach.call(svg.querySelectorAll('[data-g]'), function (el) {
      var k = el.getAttribute('data-g');
      el.style.opacity = (k === 'main' || k === g) ? 1 : 0.15;
    });
  }
  function clearFocus() {
    Array.prototype.forEach.call(svg.querySelectorAll('[data-g]'), function (el) { el.style.opacity = ''; });
  }
  rowsAll.forEach(function (row) {
    row.addEventListener('mouseenter', function () { focusBranch(row.dataset.g); });
    row.addEventListener('mouseleave', clearFocus);
    row.addEventListener('focusin', function () { focusBranch(row.dataset.g); });
    row.addEventListener('focusout', clearFocus);
  });

  // ---- URL hash ----
  // A list of key=value pairs joined by "&", e.g. #types=position,education&skill=Apex.
  // Each feature only reads and writes its own key.
  function readHash() {
    var out = {};
    location.hash.replace(/^#/, '').split('&').forEach(function (pair) {
      var i = pair.indexOf('=');
      if (i < 0) return;                          // plain anchors such as #main
      var k = pair.slice(0, i);
      var v = pair.slice(i + 1);
      try { k = decodeURIComponent(k); v = decodeURIComponent(v); } catch (e) { /* keep raw text */ }
      out[k] = v;
    });
    return out;
  }
  function writeHash(key, value) {
    var params = readHash();
    if (value) params[key] = value; else delete params[key];
    var parts = Object.keys(params).map(function (k) {
      var v = encodeURIComponent(params[k]);
      if (k === 'types') v = v.replace(/%2C/g, ',');    // keep the list readable
      return encodeURIComponent(k) + '=' + v;
    });
    var url = location.pathname + location.search + (parts.length ? '#' + parts.join('&') : '');
    try { history.replaceState(null, '', url); } catch (e) { /* e.g. sandboxed preview: the URL just isn't updated */ }
  }

  // ---- Type filter ----
  // State is one map of hidden types and one class per row (.is-hidden). Skill
  // highlighting uses its own class (.is-dimmed), so the two combine freely.
  var TYPES = ['position', 'education', 'project', 'certification'];
  var hiddenTypes = {};

  function make(tag, className, text) {
    var el = document.createElement(tag);
    if (className) el.className = className;
    if (tag === 'button') el.type = 'button';
    if (text) el.textContent = text;
    return el;
  }

  // Upgrade the legend badges into toggle buttons.
  var typeButtons = {};
  var typeGroup = body.parentNode.querySelector('.gitlog-types');
  typeGroup.setAttribute('role', 'group');
  typeGroup.setAttribute('aria-label', 'Show entry types');
  TYPES.forEach(function (type) {
    var badge = typeGroup.querySelector('.gl-badge--' + type);
    var b = make('button', 'gl-type');
    typeGroup.replaceChild(b, badge);
    var mark = make('span', 'gl-type__mark');       // drawn by CSS; aria-pressed carries the state
    mark.setAttribute('aria-hidden', 'true');
    b.appendChild(mark);
    b.appendChild(badge);
    b.addEventListener('click', function () {
      var next = {};
      TYPES.forEach(function (t) { if (hiddenTypes[t]) next[t] = true; });
      if (next[type]) delete next[type]; else next[type] = true;
      applyTypes(next, true);
    });
    typeButtons[type] = b;
  });

  // Count (a live region, so it exists before it first changes) and reset.
  var typeBar = make('div', 'gl-typebar');
  var typeStatus = make('p', 'gl-typebar__text');
  typeStatus.setAttribute('role', 'status');
  typeStatus.setAttribute('aria-live', 'polite');
  typeStatus.setAttribute('aria-atomic', 'true');
  var resetBtn = make('button', 'gl-reset', 'Show all');
  resetBtn.hidden = true;
  typeBar.appendChild(typeStatus);
  typeBar.appendChild(resetBtn);
  typeGroup.parentNode.parentNode.appendChild(typeBar);

  var empty = make('div', 'gl-empty-filter');
  var emptyText = make('p', 'gitlog-empty');
  var emptyReset = make('button', 'gl-reset', 'Show all');
  empty.hidden = true;
  empty.appendChild(emptyText);
  empty.appendChild(emptyReset);
  body.parentNode.insertBefore(empty, body.nextSibling);

  [resetBtn, emptyReset].forEach(function (btn) {
    btn.addEventListener('click', function () {
      applyTypes({}, true);
      typeButtons[TYPES[0]].focus();      // this button just disappeared
    });
  });

  // "position,education" -> the hidden map. "none" hides everything; a missing,
  // empty or unrecognised value shows everything.
  function parseTypes(value) {
    var listed = String(value || '').toLowerCase().split(',');
    var known = TYPES.filter(function (t) { return listed.indexOf(t) >= 0; });
    var out = {};
    if (!known.length && value !== 'none') return out;
    TYPES.forEach(function (t) { if (known.indexOf(t) < 0) out[t] = true; });
    return out;
  }
  function typesValue(map) {
    var on = TYPES.filter(function (t) { return !map[t]; });
    if (on.length === TYPES.length) return '';
    return on.length ? on.join(',') : 'none';
  }

  function applyTypes(map, fromUser) {
    hiddenTypes = map;
    rowsAll.forEach(function (row) {
      row.classList.toggle('is-hidden', !!map[row.dataset.type]);
      row.classList.remove('is-last');
    });
    var shown = shownRows();
    if (shown.length) shown[shown.length - 1].classList.add('is-last');

    TYPES.forEach(function (t) { typeButtons[t].setAttribute('aria-pressed', map[t] ? 'false' : 'true'); });

    var filtered = !!typesValue(map);
    resetBtn.hidden = !filtered;
    // Say nothing on a normal page load; otherwise always report the count.
    if (fromUser || filtered) {
      typeStatus.textContent = 'Showing ' + shown.length + ' of ' + rowsAll.length + ' entries';
    }

    body.classList.toggle('is-empty', !shown.length);
    empty.hidden = !!shown.length;
    emptyText.textContent = TYPES.every(function (t) { return map[t]; })
      ? '// every type is hidden'
      : '// no entries of the selected type yet';

    if (fromUser) writeHash('types', typesValue(map));
    if (skillsReady) {
      renderSkillStatus();
      draw();               // straight away, so the old graph is never painted over the new rows
    }
  }

  // ---- Skill highlighting ----
  // Click a tag to dim every row that lacks that skill. State is deliberately tiny:
  // one string (the selected skill) and one class per row (.is-dimmed), plus
  // .gl-skill-active on the rail. Nothing else is touched, so another filter
  // (e.g. by entry type) can use its own class and be combined with this one.
  var SKILL_KEY = 'skill';
  var labels = {};          // normalised skill -> display text (first spelling seen)
  var selected = '';        // normalised key of the selected skill, '' = none
  var selectedLabel = '';
  var skillsReady = false;

  // Case-insensitive, whitespace-insensitive matching.
  function norm(s) { return String(s).replace(/\s+/g, ' ').trim().toLowerCase(); }

  // Every tag of an entry lives in data-skills (joined with "|"), not only the
  // visible chips.
  rowsAll.forEach(function (row) {
    var set = {};
    (row.getAttribute('data-skills') || '').split('|').forEach(function (t) {
      var k = norm(t);
      if (!k) return;
      set[k] = true;
      if (!labels[k]) labels[k] = t.replace(/\s+/g, ' ').trim();
    });
    row._skills = set;
  });

  // Without JS the chips stay plain text; here they become real buttons.
  // The "+N" chips are counters, not skills, and stay as they are.
  Array.prototype.forEach.call(rail.querySelectorAll('.gl-tag:not(.gl-tag--more)'), function (chip) {
    var b = document.createElement('button');
    b.type = 'button';
    b.className = chip.className + ' gl-tag--btn';
    b.textContent = chip.textContent;
    b.setAttribute('aria-pressed', 'false');
    var k = norm(chip.textContent);
    if (k && !labels[k]) labels[k] = chip.textContent.trim();
    chip.parentNode.replaceChild(b, chip);
  });

  // Status bar: always present so the live region exists before it changes.
  var bar = document.createElement('div');
  bar.className = 'gl-filter';
  var status = document.createElement('p');
  status.className = 'gl-filter__text';
  status.setAttribute('role', 'status');
  status.setAttribute('aria-live', 'polite');
  status.setAttribute('aria-atomic', 'true');
  status.tabIndex = -1;
  var clearBtn = document.createElement('button');
  clearBtn.type = 'button';
  clearBtn.className = 'gl-filter__clear';
  clearBtn.textContent = 'Clear';
  clearBtn.setAttribute('aria-label', 'Clear skill highlight');
  clearBtn.hidden = true;
  bar.appendChild(status);
  bar.appendChild(clearBtn);
  body.parentNode.insertBefore(bar, body);

  function say(parts) {
    var text = parts.map(function (p) { return typeof p === 'string' ? p : p.text; }).join('');
    var quoted = parts.some(function (p) { return p.tag === 'q'; });
    var key = (quoted ? 'q:' : '') + text;
    if (status._said === key) return;   // unchanged: don't have it read out again
    status._said = key;
    while (status.firstChild) status.removeChild(status.firstChild);
    parts.forEach(function (p) {
      if (typeof p === 'string') { status.appendChild(document.createTextNode(p)); return; }
      var el = document.createElement(p.tag);
      el.textContent = p.text;      // textContent only: the skill can come from the URL
      status.appendChild(el);
    });
  }

  function applySkill(skill, updateUrl) {
    var text = skill == null ? '' : String(skill).replace(/\s+/g, ' ').trim();
    selected = norm(text);
    selectedLabel = selected ? (labels[selected] || text) : '';

    rowsAll.forEach(function (row) {
      row.classList.toggle('is-dimmed', !!selected && !row._skills[selected]);
    });
    rail.classList.toggle('gl-skill-active', !!selected);

    Array.prototype.forEach.call(rail.querySelectorAll('.gl-tag--btn'), function (b) {
      b.setAttribute('aria-pressed', selected && norm(b.textContent) === selected ? 'true' : 'false');
    });

    renderSkillStatus();
    clearBtn.hidden = !selected;
    if (updateUrl) writeHash(SKILL_KEY, selectedLabel);
    if (skillsReady) schedule();   // pressed chips are a little wider and can rewrap a row
  }

  // Counts cover the rows the type filter leaves visible.
  function renderSkillStatus() {
    if (!selected) {
      say(['Select a skill tag to highlight the entries that use it.']);
      return;
    }
    var shown = shownRows();
    var matches = shown.filter(function (r) { return !r.classList.contains('is-dimmed'); }).length;
    var filtered = shown.length < rowsAll.length;
    say(['Showing ', { tag: 'strong', text: matches + ' of ' + shown.length },
         filtered ? ' visible entries for ' : ' entries for ', { tag: 'q', text: selectedLabel },
         matches === 0 ? (filtered ? ' — no visible entry lists this skill' : ' — no entry lists this skill') : '']);
  }

  rail.addEventListener('click', function (e) {
    var b = e.target.closest ? e.target.closest('.gl-tag--btn') : null;
    if (!b || !rail.contains(b)) return;
    applySkill(norm(b.textContent) === selected ? '' : b.textContent, true);
  });
  clearBtn.addEventListener('click', function () {
    applySkill('', true);
    status.focus();                 // the button just disappeared; keep keyboard focus on the page
  });
  window.addEventListener('hashchange', function () {
    // A plain anchor (the theme's skip links) is not a change of filter.
    if (location.hash && location.hash.indexOf('=') < 0) return;
    var params = readHash();
    var types = parseTypes(params.types);
    if (typesValue(types) !== typesValue(hiddenTypes)) applyTypes(types, true);
    var want = params[SKILL_KEY] || '';
    if (norm(want) !== selected) applySkill(want, false);
  });

  // Restore both from the URL before the first drawing.
  applyTypes(parseTypes(readHash().types), false);
  applySkill(readHash()[SKILL_KEY] || '', false);

  draw();
  skillsReady = true;

  // Redraw whenever the layout can have changed: window resize, text wrapping,
  // web fonts arriving late, or switching to print layout.
  var pending = false;
  function schedule() {
    if (pending) return;
    pending = true;
    requestAnimationFrame(function () { pending = false; draw(); });
  }
  if (window.ResizeObserver) new ResizeObserver(schedule).observe(rail);
  else window.addEventListener('resize', schedule);
  window.addEventListener('load', schedule);
  if (document.fonts && document.fonts.ready) document.fonts.ready.then(schedule);
  window.addEventListener('beforeprint', schedule);
  window.addEventListener('afterprint', schedule);
  if (window.matchMedia) {
    var printQuery = window.matchMedia('print');
    if (printQuery.addEventListener) printQuery.addEventListener('change', schedule);
  }
});
</script>