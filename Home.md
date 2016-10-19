# ARK Runner Module
IARC Runner is a finite-state-machine where each state will run a module(s) depending on state. Each state-module(s) map will be performed in this module.

## Background Modules - Always Running
1. AI/Herding
2. ark-controls

## State List
1. Localise -> State-Estimation based on data from optical-flow, grid-localise
  - Altitude-Hold
  - X-Y Hold
  - Self-Estimate wrt Arena
2. Scout -> ark-detect and ark-tracking
3. Bot-Follow
  - Follow
  - Land
4. Obstacle-Avoid
5. Explore -> Independent state in-case we can have a map-creation state before we start attaching robots


