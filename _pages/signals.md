---
layout: default
permalink: /signals/
title: signals
nav: true
nav_order: 2
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 10
  sort_field: date
  sort_reverse: true
---

<div class="post">
  <div class="header-bar">
    <h1>{{ site.blog_name }}</h1>
    <h2>{{ site.blog_description }}</h2>
  </div>

  <ul class="post-list" style="list-style: none; padding-left: 0;">
    {% for post in paginator.posts %}
      <li class="card mb-4 p-4" style="background-color: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-radius: 8px;">
        <div class="d-flex flex-wrap justify-content-between align-items-center mb-2" style="font-size: 0.82rem; gap: 0.5rem;">
          <div>
            {% if post.tag %}
              <span class="badge mr-2" style="background-color: var(--global-theme-color); color: #fff; padding: 0.35em 0.65em; letter-spacing: 0.03em;">
                {{ post.tag }}
              </span>
            {% endif %}
            {% if post.verification_status %}
              <span class="badge" style="border: 1px solid #16a34a; color: #16a34a; background: transparent; padding: 0.3em 0.6em;">
                ✓ {{ post.verification_status }}
              </span>
            {% endif %}
          </div>
          <span class="text-muted">{{ post.date | date: '%b %d, %Y' }}</span>
        </div>

        <h4 class="mb-3" style="font-weight: 600; line-height: 1.35;">
          <a class="post-title" href="{{ post.source_url | default: post.url | relative_url }}" {% if post.source_url %}target="_blank" rel="noopener"{% endif %}>
            {{ post.title }}
          </a>
        </h4>

        {% if post.takeaways %}
          <ul class="mb-3" style="padding-left: 1.25rem;">
            {% for bullet in post.takeaways %}
              <li class="mb-1">{{ bullet }}</li>
            {% endfor %}
          </ul>
        {% elsif post.description %}
          <p class="mb-3">{{ post.description }}</p>
        {% endif %}

        <div class="d-flex flex-wrap justify-content-between align-items-center pt-2" style="border-top: 1px solid var(--global-divider-color); font-size: 0.85rem; gap: 0.5rem;">
          <span class="text-muted">
            {% if post.source_name %}
              Source: <a href="{{ post.source_url }}" target="_blank" rel="noopener">{{ post.source_name }}</a>
            {% endif %}
          </span>
          {% if post.proof_url %}
            <a href="{{ post.proof_url }}" target="_blank" rel="noopener" style="font-weight: 500;">
              Inspect Proof / Repo →
            </a>
          {% endif %}
        </div>
      </li>
    {% endfor %}
  </ul>

  {% include pagination.liquid %}
</div>
