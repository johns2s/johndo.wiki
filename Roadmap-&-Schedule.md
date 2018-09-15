### Nomenclature:
- git-current is the current master branch
- If a specific feature is not implemented in _any_ release (only in master), then (git-current) will be mentioned
- 0.1, etc are releases

### Release schedule:
- Release on the last day of every March, June, September, and December
  - Bugfix sometimes released other days too
- x.0.0 is a new degree of stability/major feature/new design
- X.x.0 is a feature update
  - even = major refinement and bugfixing
  - odd = big new feature(s)
- x.x.x is a refinement/security update

### Roadmap:
- 0.1 (11/06/17) bugfixes, move to GitHub, settings page, fuzzy dates, security fixes
  - 0.1.1 (11/15/17) datepicker support
- 0.2 (12/15/17) UX fixes, account deletion bugfixes, image compression for faster loading (1MB vs 10MB!), bugfixes
  - 0.2.1 (3/2/18) UX fixes
  - 0.2.2 (5/10/18) Bug & security fixes
- 0.3 (9/13/18) Recurring tasks, UX fixes & new features
- 0.4 (9/30/18) New features & polish
- 1.0 (no eta) bigfixes, design polish, stable release, official johnDo on AWS/DigitalOcean

### Planned Features:
- SMS/Email Alerts (with SendGrid or Postmark)
- Launch johnDo (live website)
- more in issues tab

### Implemented features:
- add tasks
- delete tasks
- edit tasks
- change passwords & delete your account
- Fuzzy/Semi-fuzzy dates & settings
- login and out
- WYSIWYG editing of tasks for line breaks only
- Native browser datepicker support

### johnDo.next:
- No release date
    - 2019-2020-ish
- Redesign
- Rewrite
    - Switch to MVC framework (Django or Laravel)
    - Add a frontend JS framework (angular, react, polymer, vue, aurelia, or mithril)
- Rename (taskify?)
- Social task completion/gamification
- Community-led feature requests