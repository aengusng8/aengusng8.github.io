---
layout: about
title: about
permalink: /
last_modified_at: 2026-09-27
description: "Toward superhuman intelligence through efficient, scalable, and controllable generative & world models."
keywords: Anh Nguyen, Anh Nguyen JHU, Anh Nguyen Johns Hopkins, Johns Hopkins University, PhD student, Qualcomm AI Research, generative modeling, diffusion models, multimodal intelligence
subtitle: |+
  <div class="profile-intro" data-nosnippet style="font-size: 1.05em; line-height: 1.6; margin-bottom: 16px;">
    I am a PhD student at <a href="https://www.jhu.edu/" target="_blank">Johns Hopkins University</a>, advised by Professor <a href="https://scholar.google.com/citations?user=AkEXTbIAAAAJ&hl=en" target="_blank">Vishal M. Patel</a>. Prior to my PhD, I spent three wonderful years as a predoctoral researcher at <a href="https://www.qualcomm.com/research/artificial-intelligence" target="_blank">Qualcomm</a> under the mentorship of <a href="https://scholar.google.com/citations?user=FYZ5ODQAAAAJ&hl=en" target="_blank">Principal Scientist Dr. Anh Tran</a>, publishing <span class="profile-intro__metric">six papers</span> across ECCV, CVPR, ICLR, 2 x NeurIPS, and ICCV with <span class="profile-intro__metric profile-intro__lead">five first-authored</span>, co-inventing <span class="profile-intro__metric">two U.S. patents</span>, and receiving the <span class="profile-intro__metric">Outstanding Resident Award</span>.
  </div>

  <div class="profile-opportunity-card">
    <span class="profile-opportunity-card__label">Collaborations &amp; Internships:</span>
    Open to research internships and academic–industry collaborations spanning fundamental research and real-world applications in efficient, scalable, and controllable generative &amp; world models.
  </div>

profile:
  image: profile.png
  image_cicular: true # crops the image to make it circular
  address: false

news: false # includes a list of news items
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true  # includes social icons at the bottom of a page
---

<!-- THE QUOTE BOX -->
<div class="research-thesis-card">
    <div class="research-thesis-card__inner">
        <span class="research-thesis-line">
            Toward superhuman intelligence through <span class="research-thesis-line__focus">efficient</span>, <span class="research-thesis-line__focus">scalable</span>, and <span class="research-thesis-line__focus">controllable</span> generative &amp; world models.
        </span>
    </div>
</div>


<!-- RESEARCH STATEMENT SECTION -->
<div class="research-core">
  <div class="research-core__main">
    <div class="research-core__statement" style="text-align: justify;">
      <div class="section-kicker">Research Statement</div>
      My long-term goal is to build systems that can <span class="rs-goal-em">understand, reason, plan,</span> and <span class="rs-goal-em">develop physical intuition</span> about the world while remaining <span class="rs-goal-em">efficient, scalable, and controllable</span>.
      <br><br>
      Toward this goal, my work spans <a class="rs-link" href="#selected-publications">one-step</a> generative modeling through <a class="rs-link rs-link--secondary" href="#selected-publications">pretraining</a> <span class="rs-badge-group"><a class="rs-badge" href="#selected-publications">NeurIPS</a></span> and <a class="rs-link rs-link--secondary" href="#selected-publications">distillation</a> <span class="rs-badge-group"><a class="rs-badge" href="#selected-publications">ECCV</a><a class="rs-badge" href="#selected-publications">ICCV</a></span>, efficient <a class="rs-link" href="#selected-publications">megapixel-scale</a> synthesis that <span class="rs-result">roughly halves 4K latency</span> <span class="rs-badge-group"><a class="rs-badge" href="#selected-publications">NeurIPS</a></span>, and <a class="rs-link" href="#selected-publications">controllability</a> and <a class="rs-link" href="#selected-publications">safety</a> <span class="rs-badge-group"><a class="rs-badge" href="#selected-publications">ICCV</a><a class="rs-badge" href="#selected-publications">CVPR</a></span>, including protection of photos against unauthorized image-to-video generation.
      <br><br>
      <span class="rs-label">Research Approach:</span> I enjoy carrying ideas through the full research cycle, from problem formulation and experimental design to rigorous evaluation and publication.
    </div>

    <!-- OUTSIDE THE LAB SECTION -->
    <div>
      <div class="section-kicker section-kicker--quiet">Outside the Lab</div>
      Long-distance running is my favorite way to clear my head and reset. 🏃‍♂️
    </div>

    <div class="news">
      <h2>news</h2>
      {% if site.news != blank -%}
      {%- assign news_size = site.news | size -%}
      <div class="table-responsive" {% if site.news_scrollable and news_size > 3 %}style="max-height: 10vw"{% endif %}>
        <table class="table table-sm table-borderless">
        {%- assign visible_news = site.news | where_exp: "item", "item.published != false" | reverse -%}
        {%- assign upcoming_news = visible_news | where: "date_label", "Coming soon" -%}
        {%- assign dated_news = visible_news | where_exp: "item", "item.date_label != 'Coming soon'" -%}
        {%- assign news = upcoming_news | concat: dated_news -%}
        {% if site.news_limit %}
        {% assign news_limit = site.news_limit %}
        {% else %}
        {% assign news_limit = news_size %}
        {% endif %}
        {% for item in news limit: news_limit %}
          <tr>
            <th scope="row">{% if item.date_label %}<span class="news-label--{{ item.date_label | slugify }}">{{ item.date_label | escape }}</span>{% else %}{{ item.date | date: "%b %Y" }}{% endif %}</th>
            <td>
              {% if item.inline -%}
                {%- if item.summary -%}
                  {%- capture news_summary -%}
                    {{ item.summary | markdownify | remove: '<p>' | remove: '</p>' | emojify }}
                  {%- endcapture -%}
                  {{ news_summary | strip }}
                {%- else -%}
                  {{ item.content | remove: '<p>' | remove: '</p>' | emojify }}
                {%- endif -%}
              {%- else -%}
                <a class="news-title" href="{{ item.url | relative_url }}">{{ item.title }}</a>
              {%- endif %}
            </td>
          </tr>
        {%- endfor %}
        </table>
      </div>
    {%- else -%}
      <p>No news so far...</p>
    {%- endif %}
    </div>

    <!-- Selected papers -->
    {% include selected_papers.html %}
  </div>
  {% include research_signals.html %}
</div>
