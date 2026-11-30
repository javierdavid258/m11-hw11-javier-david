# m11-hw11-javier-david

A single-page "About Me" website built with [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/getting-started/introduction/), covering my hobbies, interests, and career goals.

**Live site:** https://javierdavid258.github.io/m11-hw11-javier-david/

## Bootstrap Features Used

### Components
- **Navbar** – responsive navbar (`navbar-expand-lg`) that collapses into a toggle menu on mobile screens.
- **Cards** – used in the Hobbies section to display each hobby.
- **Buttons** – used in the hero and Contact sections (`btn-warning`, `btn-outline-light`, `btn-dark`, `btn-primary`).
- **Accordion** – used in the Career Goals section to show short, mid, and long term goals.
- **List Group** and **Badges** – used in the Interests section.

### Layout
- **Grid system** – responsive columns with `col-12 col-md-*`, `col-lg-8`, and `row-cols-1 row-cols-sm-2 row-cols-lg-4`, so content stacks on mobile and sits side by side on larger screens.

### Utilities
- **Spacing** – margin and padding utilities such as `py-5`, `p-4`, `mb-3`, `mt-3`, `me-2`, `ms-auto`, and `g-4`.
- Additional utilities: `text-center`, `fw-bold`, `bg-light`, `shadow-sm`, `rounded-circle`, `img-fluid`, and flex utilities.

Custom CSS is kept to a minimum in `style.css` (font, hero background color, and scroll offset for the fixed navbar).
