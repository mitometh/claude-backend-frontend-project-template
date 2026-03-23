# designer-ux-spec

> Generate UX specification for a bounded context.

## Usage
```
/designer-ux-spec [context]
```

## Input
Read before generating:
- Client requirements (passed by PM)
- BA's approved specs (shared via message)
- Existing frontend code and design system components

## Output

### 1. Layout
- Component hierarchy (what contains what)
- Spacing and alignment (using design tokens)
- Content zones (header, main, sidebar, footer)
- Grid/flex layout specifications

### 2. Interactions
- User flows (step-by-step actions)
- State transitions (what triggers what)
- Form behavior (validation timing, submit flow, error display)
- Loading patterns (skeleton, spinner, progressive)
- Micro-interactions (hover, focus, active states)

### 3. States
- Component x State matrix:
  - Empty, Loading, Loaded, Error, Partial
  - For each: what's shown, what's hidden, accessibility implications
- Edge cases: no data, single item, overflow, long text

### 4. Responsive
- Breakpoints (mobile, tablet, desktop)
- Mobile-first approach
- Touch targets (minimum 44x44px)
- Layout shifts between breakpoints

### 5. Accessibility
- WCAG 2.1 AA compliance
- Keyboard navigation (tab order, shortcuts)
- Screen reader announcements (aria-live, labels)
- Color contrast ratios
- Focus management (trap, restore, visible indicator)

### 6. Tokens
- New design tokens needed (if any)
- Token usage mapping (which token for which element)
