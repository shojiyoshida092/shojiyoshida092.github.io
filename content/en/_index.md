---
title: ''
summary: ''
date: 2026-11-29
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Curriculum Vitae
        url: /cv/
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: lg
      avatar:
        size: medium
        shape: circle

  - block: news
    content:
      title: 'News'
      count: 5
    design:
      columns: '1'

  - block: markdown
    content:
      title: 'Research'
      subtitle: ''
      text: |-
        A scanning tunneling microscope resolves single atoms, but the bandwidth of
        its tunnel junction and wiring limits its time resolution to the microsecond
        range. We remove that limit by driving the junction with **single-cycle
        terahertz pulses**: focused onto the tip, the THz near field acts as an
        ultrafast bias transient that gates the tunnel current within a
        sub-picosecond window. Atomic resolution and ultrafast time resolution
        become available in the same measurement.

        We apply this, together with conventional low-temperature STM and
        tunneling spectroscopy, to **two-dimensional materials** — transition metal
        dichalcogenide monolayers, twisted bilayers and moiré superlattices — where
        the local electronic structure varies on the scale of a few nanometres.

        [Read more about the research →](/research/) &nbsp;·&nbsp; [Instrumentation →](/instrumentation/)

        I welcome enquiries about collaboration, sample exchange and measurement
        time. Please get in touch.
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: Selected Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2

  - block: collection
    content:
      title: Publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
---
