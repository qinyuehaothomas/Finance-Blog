---
layout: base
---

<div class="home-page">
  <section class="hero">
    <h1>Financial Insights for Tomorrow's Markets</h1>
    <p>Expert analysis and market intelligence</p>
  </section>

  <section class="featured-posts">
    <h2>Latest Posts</h2>
    <div class="posts-grid">
      {% for post in site.posts limit:6 %}
        <article class="post-card">
          <img class="post-image" src="{{ post.cover_image | default: '/assets/images/default-cover.png' }}" alt="{{ post.title }}">
          <div class="post-content">
            <h3><a href="{{ post.url }}">{{ post.title }}</a></h3>
            <p class="subtitle">{{ post.subtitle }}</p>
            <div class="post-authors">
              {% for author in post.authors %}
                <span class="author">{{ author }}</span>
              {% endfor %}
            </div>
            <div class="post-tags">
              {% for tag in post.tags %}
                <span class="tag">{{ tag }}</span>
              {% endfor %}
            </div>
          </div>
        </article>  
      {% endfor %}
    </div>
  </section>

  <section class="sections-directory">
    <h2>Browse Sections</h2>
    <div class="sections-grid">
      <a href="/finance" class="section-card">
        <h3>Finance</h3>
      </a>
      <a href="/economy" class="section-card">
        <h3>Economy</h3>
      </a>
      <a href="/stock-prediction" class="section-card">
        <h3>Stock Prediction & Analysis</h3>
      </a>
      <a href="/comic" class="section-card">
        <h3>Comic Section</h3>
      </a>
    </div>
  </section>
</div>