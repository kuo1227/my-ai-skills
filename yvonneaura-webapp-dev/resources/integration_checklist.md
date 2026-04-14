# Landing Page Integration Checklist

Use this checklist to verify any new Landing Page integration.

## HTML Structure
- [ ] URL accepts `?id=` parameter.
- [ ] Main wrapper has `id="form-view"`.
- [ ] Success state has `id="success-view"` and class `hidden`.
- [ ] Form has `id="registrationForm"`.
- [ ] Error message box has `id="form-error"` and class `hidden`.

## Dynamic Content (data-lp)
- [ ] Site Name: `data-lp="site-name"`
- [ ] Hero Title: `data-lp="hero-title"`
- [ ] Hero Subtitle: `data-lp="hero-subtitle"`
- [ ] Form Title: `data-lp="form-title"`
- [ ] Button Text: `data-lp="btn-text"` (or target `#submit-btn-text`)
- [ ] Features: `data-lp="features-text"`
- [ ] Hero Image: `id="hero-image"`

## Form Fields
- [ ] Name input: `id="name"`
- [ ] Email input: `id="email"`
- [ ] Phone input: `id="phone"`
- [ ] Dynamic fields container: `id="dynamic-fields"`
- [ ] (Events only) Session selector: `id="session-selector"` and `id="session-select"`

## Core Logic
- [ ] Integration script included at the end of the `<body>`.
- [ ] Local testing confirms data is fetched from `/api/public/content`.
- [ ] Form submission successfully calls `/api/subscribe`.
