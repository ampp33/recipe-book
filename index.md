---
layout: default
title: Home
---

# Welcome to the Recipe Book

Discover delicious recipes for every occasion. Browse through our collection below!

## All Recipes

{% assign sorted_recipes = site.recipes | sort: 'title' %}
{% for recipe in sorted_recipes %}
<div class="recipe-card">
  <h3><a href="{{ recipe.url | relative_url }}">{{ recipe.title }}</a></h3>
  {% if recipe.description %}
  <p>{{ recipe.description }}</p>
  {% endif %}
  {% if recipe.prep_time or recipe.cook_time or recipe.servings %}
  <p class="recipe-meta">
    {% if recipe.prep_time %}<span>⏱️ Prep: {{ recipe.prep_time }}</span>{% endif %}
    {% if recipe.cook_time %}<span>🍳 Cook: {{ recipe.cook_time }}</span>{% endif %}
    {% if recipe.servings %}<span>🍽️ Servings: {{ recipe.servings }}</span>{% endif %}
  </p>
  {% endif %}
</div>
{% endfor %}

{% if site.recipes.size == 0 %}
<p>No recipes yet. Check back soon!</p>
{% endif %}
