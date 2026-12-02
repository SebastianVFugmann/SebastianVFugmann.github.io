---
layout: single
title: "Career Timeline"
permalink: /career/
author_profile: true
classes: wide
---

<div class="gitlog">

  <div class="gitlog-header">
    <p class="gitlog-branch"><span class="prompt">$</span> git log --graph --all</p>
    <div class="gitlog-legend">
      <span class="legend-item">— branch = position, project or education</span>
      <span class="legend-item">● on main = certification</span>
      <span class="legend-item">● colored = a distinct branch</span>
    </div>
  </div>

  {% assign all_items = site.positions | concat: site.certifications | concat: site.projects | concat: site.education | sort: 'date' | reverse %}

  {% if all_items.size == 0 %}
    <p class="gitlog-empty">// nothing committed yet — check back soon</p>
  {% else %}
    <div class="gitlog-body" id="gitlog-body">
      <svg class="gitlog-svg" id="gitlog-svg" aria-hidden="true"></svg>
      <ol class="gitlog-rail" id="gitlog-rail">
        {% for item in all_items %}
          {% assign start_epoch = item.date | date: '%s' %}
          {% assign month_key = item.date | date: '%Y-%m' %}

          {% if item.type == 'education' %}
            {% assign end_epoch = "" %}
            {% if item.end_date %}{% assign end_epoch = item.end_date | date: '%s' %}{% endif %}
            <li class="gl-row" data-type="education" data-start="{{ start_epoch }}" data-end="{{ end_epoch }}" data-month="{{ month_key }}">
              <div class="gl-card">
                <a class="gl-link" href="{{ item.url | relative_url }}">
                  <div class="gl-meta">
                    <span class="gl-badge">education</span>
                    <span class="gl-date">{{ item.date | date: "%b %Y" }}{% if item.end_date %} – {{ item.end_date | date: "%b %Y" }}{% else %} – present{% endif %}</span>
                  </div>
                  <p class="gl-title">{{ item.title }}</p>
                  {% if item.institution %}<p class="gl-org">{{ item.institution }}</p>{% endif %}
                  {% if item.tags %}
                    <div class="gl-tags-compact">
                      {% for tag in item.tags limit: 3 %}<span class="gl-tag">{{ tag }}</span>{% endfor %}
                    </div>
                  {% endif %}
                  <div class="gl-hover-detail">
                    {% if item.location %}<p class="gl-detail-location">{{ item.location }}</p>{% endif %}
                    <p class="gl-preview">{{ item.content | strip_html | truncatewords: 24 }}</p>
                    {% if item.tags.size > 3 %}
                      <div class="gl-tags">
                        {% for tag in item.tags offset: 3 %}<span class="gl-tag">{{ tag }}</span>{% endfor %}
                      </div>
                    {% endif %}
                    <span class="gl-more">Click for full details →</span>
                  </div>
                </a>
              </div>
            </li>
          {% elsif item.type == 'position' %}
            {% assign end_epoch = "" %}
            {% if item.end_date %}{% assign end_epoch = item.end_date | date: '%s' %}{% endif %}
            <li class="gl-row" data-type="position" data-start="{{ start_epoch }}" data-end="{{ end_epoch }}" data-month="{{ month_key }}" data-company="{{ item.company }}">
              <div class="gl-card">
                <a class="gl-link" href="{{ item.url | relative_url }}">
                  <div class="gl-meta">
                    <span class="gl-badge">position</span>
                    <span class="gl-date">{{ item.date | date: "%b %Y" }}{% if item.end_date %} – {{ item.end_date | date: "%b %Y" }}{% else %} – present{% endif %}</span>
                  </div>
                  <p class="gl-title">{{ item.title }}</p>
                  <p class="gl-org">{{ item.company }}</p>
                  {% if item.tags %}
                    <div class="gl-tags-compact">
                      {% for tag in item.tags limit: 3 %}<span class="gl-tag">{{ tag }}</span>{% endfor %}
                    </div>
                  {% endif %}
                  <div class="gl-hover-detail">
                    {% if item.location %}<p class="gl-detail-location">{{ item.location }}</p>{% endif %}
                    <p class="gl-preview">{{ item.content | strip_html | truncatewords: 24 }}</p>
                    {% if item.tags.size > 3 %}
                      <div class="gl-tags">
                        {% for tag in item.tags offset: 3 %}<span class="gl-tag">{{ tag }}</span>{% endfor %}
                      </div>
                    {% endif %}
                    <span class="gl-more">Click for full details →</span>
                  </div>
                </a>
              </div>
            </li>
          {% else %}
            <li class="gl-row" data-type="{{ item.type }}" data-start="{{ start_epoch }}" data-month="{{ month_key }}">
              <div class="gl-card">
                <a class="gl-link" href="{{ item.url | relative_url }}">
                  <div class="gl-meta">
                    <span class="gl-badge">{{ item.type }}</span>
                    <span class="gl-date">{{ item.date | date: "%b %Y" }}</span>
                  </div>
                  <p class="gl-title">{{ item.title }}</p>
                  {% if item.organization %}<p class="gl-org">{{ item.organization }}</p>{% endif %}
                  {% if item.skills %}
                    <div class="gl-tags-compact">
                      {% for skill in item.skills limit: 3 %}<span class="gl-tag">{{ skill }}</span>{% endfor %}
                    </div>
                  {% endif %}
                  <div class="gl-hover-detail">
                    {% if item.type == 'certification' %}
                      <div class="gl-chips">
                        {% if item.credential_id %}<span class="gl-chip">id: {{ item.credential_id }}</span>{% endif %}
                        {% if item.expiry_date %}<span class="gl-chip">expires {{ item.expiry_date | date: "%b %Y" }}</span>{% endif %}
                      </div>
                    {% endif %}
                    {% if item.type == 'project' %}
                      <div class="gl-chips">
                        {% if item.project_value %}<span class="gl-chip">value: {{ item.project_value }}</span>{% endif %}
                        {% if item.team_size %}<span class="gl-chip">team: {{ item.team_size }}</span>{% endif %}
                      </div>
                    {% endif %}
                    <p class="gl-preview">{{ item.content | strip_html | truncatewords: 20 }}</p>
                    {% if item.skills.size > 3 %}
                      <div class="gl-tags">
                        {% for skill in item.skills offset: 3 %}<span class="gl-tag">{{ skill }}</span>{% endfor %}
                      </div>
                    {% endif %}
                    <span class="gl-more">Click for full details →</span>
                  </div>
                </a>
              </div>
            </li>
          {% endif %}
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
  if (!rail || !svg) return;

  var INK = '#14171A';
  var PALETTE = ['#059669', '#D97706', '#0891B2', '#C026D3', '#65A30D'];
  // Add more hex values here any time — everything below reads from this
  // one array, so nothing else needs to change to make use of a new color.

  function nextColor(i) { return PALETTE[i % PALETTE.length]; }

  var RADIUS = 16;       // corner radius of the branch-out / merge curves
  var DOT_RADIUS = 9;
  // A branch's curves start/end this far from its first/last commit dot, so
  // the dot always sits on the straight part of the lane and never on a curve.
  var CURVE_REACH = DOT_RADIUS + RADIUS * 2 + 4;
  var CARD_FRAC = 0.36;  // must match $gl-card width in main.scss

  function ns(tag) { return document.createElementNS('http://www.w3.org/2000/svg', tag); }

  function branchPath(mainX, laneX, bottomY, topY, open) {
    var r = RADIUS;
    var d = 'M ' + mainX + ' ' + bottomY +
      ' C ' + mainX + ' ' + (bottomY - r) + ', ' + laneX + ' ' + (bottomY - r) + ', ' + laneX + ' ' + (bottomY - 2 * r) +
      ' L ' + laneX + ' ' + (open ? 0 : topY + 2 * r);
    if (!open) {
      d += ' C ' + laneX + ' ' + (topY + r) + ', ' + mainX + ' ' + (topY + r) + ', ' + mainX + ' ' + topY;
    }
    return d;
  }

  function draw() {
    var rows = Array.prototype.slice.call(rail.querySelectorAll('.gl-row'));
    if (!rows.length) return;

    // Reserve room above/below the rail for the first/last branch curves and
    // the dashed HEAD line, so nothing is clipped by the SVG edge.
    var firstH = rows[0].getBoundingClientRect().height;
    var lastH = rows[rows.length - 1].getBoundingClientRect().height;
    var topPad = Math.max(64, Math.ceil(CURVE_REACH - firstH / 2 + 8));
    var bottomPad = Math.max(40, Math.ceil(CURVE_REACH - lastH / 2 + 16));
    rail.style.paddingTop = topPad + 'px';
    rail.style.paddingBottom = bottomPad + 'px';

    var railRect = rail.getBoundingClientRect();
    var height = rail.offsetHeight;
    var width = body.clientWidth;
    svg.setAttribute('width', width);
    svg.setAttribute('height', height);
    svg.setAttribute('viewBox', '0 0 ' + width + ' ' + height);
    while (svg.firstChild) svg.removeChild(svg.firstChild);

    var centers = rows.map(function (r) {
      var rect = r.getBoundingClientRect();
      return (rect.top - railRect.top) + rect.height / 2;
    });

    var mainX = width / 2;
    var bodyLeft = body.getBoundingClientRect().left;

    // Every branch runs on a lane in the gutter between the main line and the
    // cards, never through a card. Each commit is a dot ON the lane at the
    // card's vertical centre, joined to the card by a short stub. Because the
    // dot is placed on the lane itself (not in the gap between rows), it can't
    // drift off its line however the rows are spaced.
    var gutter = width * (1 - 2 * CARD_FRAC) / 2;   // main line -> card edge
    var posLaneX = mainX - gutter * 0.5;            // left: positions
    var eduLaneX = mainX + gutter * 0.35;           // right, inner: education
    var projLaneX = mainX + gutter * 0.75;          // right, outer: projects

    var mainLine = ns('line');
    mainLine.setAttribute('x1', mainX); mainLine.setAttribute('x2', mainX);
    mainLine.setAttribute('y1', 0); mainLine.setAttribute('y2', height);
    mainLine.setAttribute('stroke', INK);
    mainLine.setAttribute('stroke-width', 3);
    svg.appendChild(mainLine);

    function addPath(d, color, dashed) {
      var p = ns('path');
      p.setAttribute('d', d);
      p.setAttribute('stroke', color);
      p.setAttribute('stroke-width', 3);
      p.setAttribute('fill', 'none');
      if (dashed) p.setAttribute('stroke-dasharray', '4,4');
      svg.appendChild(p);
    }

    function addLine(x1, y1, x2, y2, color) {
      var l = ns('line');
      l.setAttribute('x1', x1); l.setAttribute('y1', y1);
      l.setAttribute('x2', x2); l.setAttribute('y2', y2);
      l.setAttribute('stroke', color);
      l.setAttribute('stroke-width', 2);
      svg.appendChild(l);
    }

    function addDot(x, y, color) {
      var c = ns('circle');
      c.setAttribute('cx', x); c.setAttribute('cy', y); c.setAttribute('r', DOT_RADIUS);
      c.setAttribute('fill', color);
      svg.appendChild(c);
    }

    // Certifications: a single point in time, not a branch — a neutral dot
    // directly on the main line with a straight connector out to the card.
    var certRows = rows.map(function (r, i) { return { r: r, i: i }; })
      .filter(function (o) { return o.r.dataset.type === 'certification'; });

    certRows.forEach(function (o) {
      var y = centers[o.i];
      var cardRect = o.r.querySelector('.gl-card').getBoundingClientRect();
      var bodyRect = body.getBoundingClientRect();
      var certCardX = (cardRect.left - bodyRect.left) + cardRect.width / 2;
      addLine(mainX, y, certCardX, y, INK);
      addDot(mainX, y, INK);
    });

    // Positions: consecutive same-company positions (ignoring non-position
    // rows in between) merge into one branch with multiple commits inside
    // it. The current role, if it has no end date, stays open with a
    // dashed line to the top (HEAD).
    var positions = rows.map(function (r, i) { return { r: r, i: i }; })
      .filter(function (o) { return o.r.dataset.type === 'position'; });

    var posGroups = [];
    positions.forEach(function (o) {
      var company = o.r.dataset.company;
      var last = posGroups[posGroups.length - 1];
      if (last && last.company === company) { last.rows.push(o.i); }
      else posGroups.push({ kind: 'position', company: company, rows: [o.i] });
    });

    // Projects: grouped by consecutive same-month, same branch/merge
    // treatment as positions.
    var projRows = rows.map(function (r, i) { return { r: r, i: i }; })
      .filter(function (o) { return o.r.dataset.type === 'project'; });

    var projGroups = [];
    projRows.forEach(function (o) {
      var month = o.r.dataset.month;
      var last = projGroups[projGroups.length - 1];
      if (last && last.month === month) { last.rows.push(o.i); }
      else projGroups.push({ kind: 'project', month: month, rows: [o.i] });
    });

    // Education: a branch like a position, but on its own lane so it can run
    // in parallel with positions and projects. Rows are sorted by START date
    // only, so the merge-back point is derived from the END date: it lands
    // just above the first row that started on or before the degree ended,
    // which makes the branch visibly span every concurrent row (e.g. a TA job
    // held during the degree). No end date = still studying: stays open
    // (dashed) up to HEAD.
    var eduGroups = rows.map(function (r, i) { return { r: r, i: i }; })
      .filter(function (o) { return o.r.dataset.type === 'education'; })
      .map(function (o) {
        var open = o.r.dataset.end === '';
        var topIdx = o.i;
        if (!open) {
          var endEpoch = parseInt(o.r.dataset.end, 10);
          for (var k = 0; k <= o.i; k++) {
            if (parseInt(rows[k].dataset.start, 10) <= endEpoch) { topIdx = k; break; }
          }
        }
        return { kind: 'education', rows: [o.i], topIdx: topIdx, open: open };
      });

    // One combined list, sorted by earliest row (= chronological, newest
    // first), so palette assignment reflects true encounter order across
    // both lanes rather than two independent counters.
    var allGroups = posGroups.concat(projGroups, eduGroups).sort(function (a, b) {
      return a.rows[0] - b.rows[0];
    });

    var newestPositionIdx = allGroups.findIndex(function (g) { return g.kind === 'position'; });

    allGroups.forEach(function (g, idx) {
      var color = nextColor(idx);
      var isLeft = g.kind === 'position';
      var laneX = isLeft ? posLaneX : (g.kind === 'education' ? eduLaneX : projLaneX);
      var firstIdx = g.kind === 'education' ? g.topIdx : g.rows[0];
      var lastIdx = g.rows[g.rows.length - 1];
      var ongoing = g.kind === 'education'
        ? g.open
        : g.kind === 'position' && idx === newestPositionIdx && rows[g.rows[0]].dataset.end === '';

      // Curves start/end CURVE_REACH beyond the outermost commit dots, which
      // keeps them inside the first/last card's own height: they can never
      // run into a neighbouring group's curves or hide behind another card.
      var bottomY = centers[lastIdx] + CURVE_REACH;
      var topY = ongoing ? 0 : centers[firstIdx] - CURVE_REACH;
      addPath(branchPath(mainX, laneX, bottomY, topY, ongoing), INK, ongoing);

      g.rows.forEach(function (rowIdx) {
        var cardRect = rows[rowIdx].querySelector('.gl-card').getBoundingClientRect();
        var cardEdge = (isLeft ? cardRect.right : cardRect.left) - bodyLeft;
        addLine(laneX, centers[rowIdx], cardEdge, centers[rowIdx], INK);
        addDot(laneX, centers[rowIdx], color);
      });
    });
  }

  draw();

  // Flip the hover-detail panel above the card instead of below when there
  // isn't enough viewport space beneath it — otherwise the last row (and
  // any row near the bottom of the screen) gets clipped or pushes in a
  // scrollbar.
  function setupHoverFlip() {
    var cards = rail.querySelectorAll('.gl-card');
    cards.forEach(function (card) {
      var detail = card.querySelector('.gl-hover-detail');
      if (!detail) return;

      function check() {
        card.classList.remove('gl-flip-up');
        var rect = card.getBoundingClientRect();
        var neededSpace = detail.scrollHeight + 16;
        var spaceBelow = window.innerHeight - rect.bottom;
        if (spaceBelow < neededSpace) {
          card.classList.add('gl-flip-up');
        }
      }

      card.addEventListener('mouseenter', check);
      card.addEventListener('focusin', check);
    });
  }
  setupHoverFlip();

  var resizeTimer;
  window.addEventListener('resize', function () {
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(draw, 150);
  });
  window.addEventListener('load', draw);
});
</script>