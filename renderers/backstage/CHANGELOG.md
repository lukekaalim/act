# @lukekaalim/act-backstage

## 5.1.0

### Minor Changes

- a69436e: Changed the order nodes are processed in backstage to: Destroyed, Created, Updated

## 5.0.0

### Major Changes

- bd1062a: Added new RenderRoot arguments to various RenderSpace methods, so builders can customise root handling per RenderRoot props

## 4.1.0

### Minor Changes

- 9a4f523: Nodes are created root-to-leaf, but are given their props in opposite order

## 4.0.0

### Major Changes

- 41b49aa: Upgraded NodeBuilder to pass element during destruction, fixed Sprites not being assigned materials in act-three, and act-three objects will set ref to null on destruction

## 3.2.1

### Patch Changes

- Updated dependencies [2ed02cf]
  - @lukekaalim/act@5.0.0
  - @lukekaalim/act-recon@4.0.1

## 3.2.0

### Minor Changes

- bf3138f: Added PrimitiveRegistry for dynamically adding more elements to act-three, implemented in backstage

### Patch Changes

- Updated dependencies [bf3138f]
  - @lukekaalim/act@4.3.0

## 3.1.1

### Patch Changes

- Updated dependencies
  - @lukekaalim/act-recon@4.0.0
  - @lukekaalim/act@4.2.0

## 3.1.0

### Minor Changes

- bcbd299: SSR API for @lukekaalim/act-web

### Patch Changes

- beec21c: Fixed Web text element rehydration, remove nodejs dependencies from dehydration
- Updated dependencies [bcbd299]
- Updated dependencies [beec21c]
  - @lukekaalim/act-recon@3.1.0
  - @lukekaalim/act@4.1.0

## 3.0.0

### Major Changes

- 6658c01: Internal Refactor!
- afd247e: Another major refactor! So everything is broken. Good luck!
- b3f6c49: Added debug capabilities and protocol

### Patch Changes

- Updated dependencies [6658c01]
- Updated dependencies [fdf1557]
- Updated dependencies [ccb3900]
- Updated dependencies [afd247e]
- Updated dependencies [2984273]
- Updated dependencies [b3f6c49]
- Updated dependencies [c5e8775]
  - @lukekaalim/act-recon@3.0.0
  - @lukekaalim/act@4.0.0

## 3.0.0-alpha.0

### Major Changes

- b3f6c49: Added debug capabilities and protocol

### Patch Changes

- Updated dependencies [b3f6c49]
  - @lukekaalim/act-recon@3.0.0-alpha.0

## 2.0.0

### Major Changes

- Scheduling refactor

### Patch Changes

- Updated dependencies
  - @lukekaalim/act-recon@2.0.0

## 1.3.0

### Minor Changes

- Added support for keys/reordering elements without unmounting them

### Patch Changes

- Updated dependencies
  - @lukekaalim/act-recon@1.2.0
  - @lukekaalim/act@3.2.0

## 1.2.1

### Patch Changes

- 0017c07: Fix packages emitting debugging console logs
- Updated dependencies [0017c07]
  - @lukekaalim/act-recon@1.1.1

## 1.2.0

### Minor Changes

- 4381035: Added error boundaries

### Patch Changes

- Updated dependencies [4381035]
  - @lukekaalim/act-recon@1.1.0
  - @lukekaalim/act@3.1.0
