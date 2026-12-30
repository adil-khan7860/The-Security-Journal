---
layout: default
title: Articles
permalink: /articles/
---

<section class="hero">

    <p class="terminal-line">
        adil@security-journal:~$ ls articles/
    </p>

    <h1>
        Articles &
        <span>Write-ups.</span>
    </h1>

    <p class="hero-description">
        Technical notes, practical security research,
        and lessons learned through hands-on exploration.
    </p>

</section>

<section class="section">

    {% for post in site.posts %}

    <article class="post-card">

        <span class="post-date">
            {{ post.date | date: "%d %b %Y" }}
        </span>

        <h3>
            <a href="{{ post.url | relative_url }}">
                {{ post.title }}
            </a>
        </h3>

        <p>
            {{ post.description | default: post.excerpt | strip_html | truncate: 180 }}
        </p>

    </article>

    {% else %}

    <p class="muted">No articles published yet.</p>

    {% endfor %}

</section>
