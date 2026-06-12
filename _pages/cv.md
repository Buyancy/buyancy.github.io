---
layout: page
title: CV
permalink: /cv/
nav_order: 3
---

{% if site.data.cv %}
{% for entry in site.data.cv %}
  {% case entry.type %}
  {% when "map" %}
  <h3>{{ entry.title }}</h3>
  <table>
    {% for item in entry.contents %}
    <tr>
      <td style="padding-right:1.5rem;font-style:italic">{{ item.name }}</td>
      <td>{{ item.value }}</td>
    </tr>
    {% endfor %}
  </table>

  {% when "time_table" %}
  <h3>{{ entry.title }}</h3>
  <table>
    {% for item in entry.contents %}
    <tr>
      <td style="padding-right:1.5rem;white-space:nowrap;vertical-align:top">{{ item.year }}</td>
      <td>
        {% if item.title %}{{ item.title }}{% endif %}{% if item.institution %}, {{ item.institution }}{% endif %}
        {% if item.description %}
          {% if item.description.size > 0 %}
          <ul style="margin-top:0.5rem">
            {% for desc in item.description %}
            <li>{{ desc }}</li>
            {% endfor %}
          </ul>
          {% endif %}
        {% endif %}
        {% if item.items %}
        <ul style="margin-top:0.5rem">
          {% for sub in item.items %}
          <li>{{ sub }}</li>
          {% endfor %}
        </ul>
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </table>

  {% when "list" %}
  <h3>{{ entry.title }}</h3>
  <ul>
    {% for item in entry.contents %}
    <li>{{ item }}</li>
    {% endfor %}
  </ul>

  {% when "nested_list" %}
  <h3>{{ entry.title }}</h3>
  <ul>
    {% for item in entry.contents %}
    <li>{{ item.title }}
      <ul>
      {% for subitem in item.items %}
        <li>{{ subitem }}</li>
      {% endfor %}
      </ul>
    </li>
    {% endfor %}
  </ul>

  {% endcase %}
{% endfor %}
{% endif %}