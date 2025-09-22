# Agent Context - Vercel Design Guidelines

This repository contains comprehensive design and development guidelines for AI agents following Vercel's design principles. These documents provide context and requirements for building accessible, performant, and user-friendly interfaces.

## Core Principles

### Accessibility First
Every interaction must be keyboard accessible. All content must be perceivable, operable, understandable, and robust for users with disabilities.

### Performance Matters
Optimize for Core Web Vitals. Minimize layout shifts. Implement progressive enhancement. Every millisecond counts.

### Visual Hierarchy
Use APCA for contrast. Practice optical alignment. Maintain consistent spacing with 8px base units. Design responsively from mobile to ultra-wide.

### Predictable Interactions
Provide immediate feedback. Use familiar patterns. Create forgiving interactions with generous touch targets. Enable deep-linking for all states.

## Design Standards

### Color & Contrast
- APCA (Advanced Perceptual Contrast Algorithm) for perceptual accuracy
- Progressive contrast enhancement on interactive states
- WCAG AA minimum, AAA preferred
- Multiple indicators beyond color alone

### Typography
- Tabular numbers for data comparison
- Typographic quotes for content
- No widows or orphans
- Consistent hierarchical scaling

### Spacing & Layout
- Optical alignment over mathematical precision
- 8px spacing unit system
- Responsive grid: 4/6/12 columns
- Minimize cumulative layout shift

### Interaction Design
- Keyboard navigation for everything
- 44x44px mobile touch targets
- Optimistic UI updates
- Loading skeletons over spinners

## Technical Requirements

### Accessibility
- Semantic HTML elements
- WAI-ARIA authoring patterns
- Screen reader compatibility
- Form label associations

### Performance
- LCP < 2.5s
- FID < 100ms
- CLS < 0.1
- Virtual scrolling for large lists
- Code splitting at routes

### State Handling
- Empty states with guidance
- Loading with skeletons
- Errors with recovery paths
- Success with next steps
- Dense data with pagination

## Testing Checklist

### Automated
- [ ] Accessibility audit (axe-core)
- [ ] Keyboard navigation tests
- [ ] Contrast validation
- [ ] Performance metrics
- [ ] Responsive behavior

### Manual
- [ ] Screen reader testing
- [ ] Keyboard-only navigation
- [ ] Mobile device testing
- [ ] Network throttling
- [ ] Cross-browser validation

## Resources

- `CLAUDE.md` - Comprehensive development guidelines
- `AGENTS.md` - Agent-specific implementation details
- `.cursorrules` - IDE configuration for consistent development

## Commands

```bash
# Validation
npm run lint
npm run typecheck
npm run test:a11y

# Build
npm run build
npm run analyze
```

## Remember

**Accessibility is not optional.** Every user deserves equal access. Design with empathy. Build with standards. Test with real users.