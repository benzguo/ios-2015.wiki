### Maintainable Layouts (Stack View)
* If there are many constraints, reassembling is a pain
* More maintainable option = stack view
   * similar to flexbox
* handles `hidden` automatically by collapsing
* animations are automatic
* composable (app store detail page example)
* lightweight
* *Start with stack view, use constraints as needed*

### Feeding the Layout Engine
#### Changing constraints
* Don't add/remove constraints
* Never deactivate in self.view.constraints
  * not all of those constraints belong to you
*  `[NSLayoutConstraints activateConstraints:...]`
* constraint changes can be animated

#### View Sizing
* Certain views have `intrinsicContentSize`
  * labels and image views
* Layout size is not guaranteed
* Use constraints first – only override `intrinsicContentSize` for specific reasons
  * you're responsible for invalidating it
* Use proportions!

##### Self-sizing table view cells
* Needs to get size from constraints
* Take advantage of proportions
* Demo: label must be at least as tall as image

#### Priorities
* Ambiguity happens when there's more than one layout solution
  * not enough constraints
  * equal, non-required priorities
* Priorities go from 1-1000
  * defaultHigh = 750, DefaultLow = 250

##### Content Priorities
* How a view handles its content
* By default, not set as required
* Types
  * Content hugging (how a view hugs its content, e.g. text)
  * Compression resistance (how a view resists squishing)
* Look out for competing priorities

#### Alignment
* Aligning baselines
  * Use `firstBaseline` and `lastBaseline`
    * Aligns text better than top or bottom
* Leading and Trailing
  * Always use instead of left/right
  * Helps with localization

#### Alignment Rects
* Usually (not always) same as frame
* Includes critical content only (e.g. no shadow)
* Can override `alignmentRectInsets`
* Use view debugging option -> Show Alignment Rectangles
  * can also use `alignmentRectForFrame` in LLDB

#### The Layout Cycle
* Run Loop -> Constraints Change -> Deferred Layout Pass
* Constraint changes:
  * activating/deactivating
  * adding/removing views
  * changing certain controls
* Deferred layout pass:
  * Two passes through view hierarchy
    * Update constraints
      * request via `setNeedsUpdateConstraints()`
      * often not needed
    * Reassign view frames
      * call `layoutSubviews()` traversing view hierarchy
* Changing constraints by calling `setNeedsUpdateConstraints` can be faster

##### Overriding layoutSubviews 
* Override when constraints are insufficient
* Fine to invalidate layout within subtree (before calling super)
* Don't call `setNeedsUpdateConstraints()`
* Don't invalidate layout outside your subtree (can cause layout feedback loops)
  * Be careful: can indirectly invalidate layout by modifying constraints

#### Interacting with legacy layout
* `translatesAutoresizingMaskIntoConstraints` 
* if yes, auto layout will generate constraints implementing `autoresizingMask`
* set to false when using constraints
  * Note: defaults to true for programmatically created views

#### Layout Constraint Creation
* New: Layout anchors
  * much more concise

#### Constraining Negative Space
* Before: use dummy views
  * inefficient, clutters view hierarchy
* New: `UILayoutGuide`
  * Constrain just like a view
* `UIView` now exposes `layoutMarginsGuide`

#### Debugging Your Layout
##### Conflicting constraints
* check `translatesAutoresingMaskIntoConstraints`
* look at broken constraint
* add identifiers to constraints to make it easier to read logs
* set accessibility identifiers -> identifies views in logs
* set identifiers on layout guides
* Use `constraintsAffectingLayoutForAxis`

##### Ambiguous Layouts
* Causes:
  * Too few constraints
  * Conflicting priorities
* Diagnostic tools
  * Interface builder
  * `po [self.view _autolayoutTrace]`
  * Debug -> View Debugging
  * Look at View Debugger
  * `po [self.view hasAmbiguityInLayout]`
  * `[self.view exerciseAmbiguityInLayout]` 


  


