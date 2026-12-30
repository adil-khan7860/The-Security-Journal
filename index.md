---
layout: default
title: Home
---

<section class="hero">

    <p class="terminal-line">
        adil@security-journal:~$ whoami
    </p>

    <h1>
        The Security
        <span>Journal.</span>
    </h1>

    <p class="hero-description">
        Documenting hands-on penetration testing, CTF challenges,
        web application security research, vulnerability analysis,
        and practical cybersecurity projects.
    </p>

</section>

<section class="section">

    <h2>~/latest-articles</h2>

    {% for post in site.posts limit:5 %}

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

    <p class="muted">
        No articles published yet. Stay tuned!
    </p>

    {% endfor %}

</section>
