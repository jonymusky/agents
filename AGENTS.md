# AGENTS.md - AI Agent Development Guidelines

## UI/UX Design Principles for AI Agents

### Visual Design

#### Color & Contrast
- Implement APCA (Advanced Perceptual Contrast Algorithm) for all color decisions
- Design interactive states with progressive contrast enhancement:
  - Base state: Meet minimum WCAG requirements
  - `:hover` state: +10% contrast increase
  - `:active` state: +15% contrast increase
  - `:focus` state: High contrast outline (3:1 minimum)
- Use color as enhancement, not sole indicator (add icons, patterns, or text)
- Test with color blindness simulators

#### Typography
- Configure tabular numbers for data-heavy interfaces:
  ```css
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" on;
  ```
- Use smart quotes in content: "" for primary, '' for nested
- Prevent widows/orphans:
  - CSS: `orphans: 3; widows: 3;`
  - Manual: Add `&nbsp;` between last two words
- Typography scale: 1.2 ratio (minor third) or 1.25 ratio (major third)

#### Spacing & Layout
- Optical alignment checklist:
  - Icons may need -1px vertical adjustment
  - Round elements need +1-2px padding for visual weight
  - Text baselines should align across columns
- Grid specifications:
  - 8px base unit for spacing
  - 12-column grid for desktop
  - 6-column grid for tablet
  - 4-column grid for mobile
- Responsive breakpoints:
  - Mobile: 320-767px
  - Tablet: 768-1023px
  - Desktop: 1024-1439px
  - Wide: 1440px+

### Interaction Patterns

#### Keyboard Navigation
- Tab order must follow visual hierarchy
- Implement skip links for content-heavy pages
- Custom components must support:
  - Tab/Shift+Tab for navigation
  - Enter/Space for activation
  - Arrow keys for selection
  - Escape for dismissal
- Focus trap implementation for modals and dropdowns

#### Touch Targets
- Mobile: 44x44px minimum (48x48px preferred)
- Desktop: 24x24px minimum (32x32px for primary actions)
- Spacing between targets: 8px minimum
- Consider thumb reach zones on mobile

#### Feedback Mechanisms
- Immediate visual feedback (<100ms)
- Loading states for operations >300ms
- Progress indicators for operations >1s
- Success/error states with clear messaging
- Optimistic updates with rollback on failure

### Accessibility Implementation

#### ARIA Patterns
- Use landmarks: `role="navigation"`, `role="main"`, `role="complementary"`
- Live regions for dynamic content: `aria-live="polite"` or `aria-live="assertive"`
- Descriptive labels: `aria-label`, `aria-labelledby`, `aria-describedby`
- State indicators: `aria-expanded`, `aria-selected`, `aria-checked`

#### Screen Reader Support
- Test with multiple screen readers:
  - Windows: NVDA (free), JAWS
  - macOS: VoiceOver (built-in)
  - Mobile: TalkBack (Android), VoiceOver (iOS)
- Announce dynamic changes using `aria-live` regions
- Provide context for complex interactions

#### Form Accessibility
- Every input needs a label (visible or `aria-label`)
- Group related fields with `<fieldset>` and `<legend>`
- Error messages linked with `aria-describedby`
- Required fields marked with `aria-required="true"`
- Invalid fields marked with `aria-invalid="true"`

### Performance Optimization

#### Rendering Performance
- Use CSS containment: `contain: layout style paint`
- Implement virtual scrolling for long lists
- Debounce expensive operations (search, filter)
- Use `will-change` sparingly for animations
- Minimize reflows and repaints

#### Loading Strategies
- Skeleton screens for initial load
- Progressive enhancement for complex features
- Lazy loading for below-fold content
- Code splitting at route level
- Preload critical resources

#### State Handling
- Empty states: Helpful message + action button
- Loading states: Skeleton or progress indicator
- Error states: Clear message + retry option
- Success states: Confirmation + next steps
- Dense data: Pagination or virtual scrolling

## Agent-Specific Guidelines

### Conversational UI
- Message alignment: User (right), Agent (left)
- Typing indicators during processing
- Timestamp every 5 messages or 5 minutes
- Allow message editing and regeneration
- Implement conversation threading

### Code Generation
- Syntax highlighting with appropriate theme
- Line numbers for reference
- Copy button with confirmation
- Diff view for changes
- Language detection and indication

### Data Visualization
- Responsive charts that scale appropriately
- Accessible data tables as fallback
- Interactive tooltips with keyboard support
- Export options (PNG, CSV, JSON)
- Color-blind safe palettes

### Error Handling
- User-friendly error messages (no stack traces)
- Actionable recovery suggestions
- Fallback UI for critical failures
- Error boundary implementation
- Logging for debugging (not exposed to users)

## Testing Requirements

### Automated Testing
```javascript
// Accessibility testing
test('meets WCAG AA standards', async () => {
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});

// Keyboard navigation
test('navigable via keyboard', async () => {
  await userEvent.tab();
  expect(button).toHaveFocus();
});

// Screen reader announcements
test('announces changes to screen readers', async () => {
  const liveRegion = screen.getByRole('status');
  expect(liveRegion).toHaveTextContent('Updated successfully');
});
```

### Manual Testing Checklist
- [ ] Keyboard-only navigation
- [ ] Screen reader compatibility
- [ ] Color contrast validation
- [ ] Mobile touch interaction
- [ ] Responsive behavior (320px to 2560px)
- [ ] Performance metrics (LCP, FID, CLS)
- [ ] Cross-browser compatibility
- [ ] Offline functionality
- [ ] Error recovery flows

## Deployment Considerations

### Performance Budgets
- First Contentful Paint: <1.8s
- Time to Interactive: <3.9s
- Cumulative Layout Shift: <0.1
- JavaScript bundle: <200KB gzipped
- CSS bundle: <50KB gzipped

### Monitoring
- Real User Monitoring (RUM) for performance
- Error tracking with user context
- Analytics for interaction patterns
- A/B testing for UX improvements
- Accessibility audit automation