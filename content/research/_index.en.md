---
title: Scientific research
date: 2024-04-01

type: landing

sections:
  - block: portfolio
    id: projects
    content:
      title: Research projects
      filters:
        folders:
          - research
      # Default filter index (e.g. 0 corresponds to the first `filter_button` instance below).
      default_button_index: 0
      # Filter toolbar: filter by project status (front matter `status: ongoing | completed`,
      # default: ongoing). Topic tags are shown as clickable chips on each project instead.
      buttons:
        - name: Ongoing
          filter: .js-status-ongoing
        - name: Completed
          filter: .js-status-completed
        - name: All
          filter: '*'
    design:
      # Choose how many columns the section has. Valid values: '1' or '2'.
      columns: '1'
      view: showcase-authors
      # For Showcase view, flip alternate rows?
      flip_alt_rows: false

  # - block: slider
  #   content:
  #     slides:
  #     - title: 👋 Welcome to the group
  #       content: Take a look at what we're working on...
  #       align: center
  #       background:
  #         image:
  #           filename: coders.jpg
  #           filters:
  #             brightness: 0.7
  #         position: right
  #         color: '#666'
  #     - title: Lunch & Learn ☕️
  #       content: 'Share your knowledge with the group and explore exciting new topics together!'
  #       align: left
  #       background:
  #         image:
  #           filename: contact.jpg
  #           filters:
  #             brightness: 0.7
  #         position: center
  #         color: '#555'
  #     - title: World-Class Semiconductor Lab
  #       content: 'Just opened last month!'
  #       align: right
  #       background:
  #         image:
  #           filename: welcome.jpg
  #           filters:
  #             brightness: 0.5
  #         position: center
  #         color: '#333'
  #       link:
  #         icon: graduation-cap
  #         icon_pack: fas
  #         text: Join Us
  #         url: ../contact/
  #   design:
  #     # Slide height is automatic unless you force a specific height (e.g. '400px')
  #     slide_height: ''
  #     is_fullscreen: true
  #     # Automatically transition through slides?
  #     loop: false
  #     # Duration of transition between slides (in ms)
  #     interval: 2000
---
