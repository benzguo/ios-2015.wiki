#### Overview
* 2D physics-inspired animation system
* Sliding bounce example
  * Provide context for animation `UIDynamicAnimator`
  * Keep track of behaviors (eg `UIGravityBehavior`
  * `UIDynamicItems` are associated with one or more behaviors

#### Collision Bounds
* `UIDynamicItemCollisionBoundsType`: rectangle, ellipse, path
  * no concave shapes
* `UIDynamicItemGroup`
  * Makes multiple items behave as one
  * group cannot contain other groupes
* Force example
  * force modeled as vector (length, direction)
  * `UIPushBehavior` applies a force (continuous or instantaneous (impulse))

#### UIFieldBehavior
* evaluated at each point within a region
* `UIGravityBehavior` is a field
* field types: linear, radial, noise, turbulence, etc.
* Sticky corners example - "chat heads" physics
  * debug mode to overlay physics field
* To enable debugging, set `debugEnabled` to true on your dynamic item in LLDB
  * can also change `debugInterval` and `debugAnimationSpeed`

#### UIDynamicItemBehavior
* new: `charge`
* new: `anchored` (for boundaries)

#### UIAttachmentBehavior
* Limit attachment (rope instead of rod/spring)
* Fixed attachment
   * no relative movement (like welded rod)
* Pin attachment
   * allows rotation around anchor point
* Sliding attachment
  * axis of translation - prevents relative rotation of items
  * Demo: use sliding attachment for bouncing sliding view

#### UISnapBehavior
* Snap a view in place
* new: customizable damping

#### `UIVisualEffectView`
* Stylish overlays
  * `UIBlurEffect` -> `UIVisualEffectView`
* new: can animate bounds & blur
* Anatomy of an effect
  * "Offcreen pass"
    * move capture area off screen
    * apply effect
    * copy back in capture area
  * Offscreen passes happen for:
    * alpha, masking, blur, vibrancy, snapshotting
* How to debug a visual effect view?
* `po [myEffectView _whatsWrongWithThisEffect]`

#### UIKit dynamics and auto layout
* `dynamicsView.translatesAutoresizingMaskIntoConstraints = true`
* 




