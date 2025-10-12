---
layout: base
---

<section class="about-section">
  <h2>About The Finance Chronicles</h2>
  <p>The Finance Chronicles is your go-to source for insightful articles, analysis, and commentary on finance and stock market trends. Our mission is to empower our readers with the knowledge and tools needed to make smarter financial decisions.</p>
  <br>
  <p>Join us in exploring the dynamic world of finance, where we break down complex concepts and provide practical insights that can help you navigate the ever-changing landscape of the financial market.</p>
</section>

<section class="team-section">
  <h2>Our Team</h2>
  <div class="team-grid">
    {% for member in site.data.member_info %}
      {% assign filename = member.name | downcase | replace: " ", "-" %}
      <div class="team-member">
        <img 
          src="/assets/images/team/{{ filename }}.jpg" 
          alt="{{ member.name }}"
          onerror="this.onerror=null; this.src='/assets/images/team/{{ filename }}.png';"
        >
        {% if member.link %}
        <p><a href="{{ member.link }}" target="_blank">LinkedIn</a></p>
        {% endif %}
        <p><h3>{{ member.name }}</h3></p>
        <p>{{ member.role }}</p>
        <p class="school">{{ member.school }}</p>
      </div>
    {% endfor %}
  </div>
</section>


<section class="why-us-section">
  <h2>Why Choose The Finance Chronicles?</h2>
  <div class="why-us-grid">
    <div class="why-card">
      <p>Explore the latest student researched tools and services that can take your financial management to the next level. Our expert analysis will help you identify the most effective solutions for your financial needs.</p>
    </div>
    <div class="why-card">
      <p>Unlock Your Financial Potential</p>
    </div>
    <div class="why-card">
      <p>Discover invaluable tips and tricks to optimize your financial strategies and gain confidence in managing your investments. Overcome common concerns related to fraud, privacy, and security with our expert guidance.</p>
    </div>
  </div>
</section>