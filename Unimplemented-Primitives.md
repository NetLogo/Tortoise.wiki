This page notates which primitives are missing and a rough roadmap for when (sequentially) I plan to implement them.

Stuff that's "High" and "Medium" priority is expected to be in Tortoise v1.0.

#### Pivotal (Priority: High)

  * acos
  * approximate-hsb
  * approximate-rgb
  * asin
  * at-points
  * **breeds**-at
  * clear-links
  * create-ordered-**breeds**
  * date-and-time
  * diffuse4
  * downhill
  * downhill4
  * e
  * extract-hsb
  * extract-rgb
  * hatch-**breeds**
  * home
  * hsb
  * in-cone
  * is-agent?
  * is-agentset?
  * is-directed-link?
  * is-link-set?
  * is-list?
  * is-number?
  * is-patch?
  * is-patch-set?
  * is-turtle-set?
  * is-undirected-link?
  * link-heading
  * link-length
  * link-with
  * ln
  * max-n-of
  * median
  * min-n-of
  * modes
  * netlogo-applet?
  * netlogo-web? (new prim)
  * netlogo-version
  * patch-at-heading-and-distance
  * patch-size
  * pi
  * random-exponential
  * random-gamma
  * random-normal
  * random-poisson
  * random-pxcor
  * random-pycor
  * remainder
  * replace-item
  * rgb
  * shapes
  * shuffle
  * sort-by
  * sort-on
  * sprout-**breeds**
  * standard-deviation
  * startup
  * tan
  * uphill
  * uphill4
  * with-max
  * with-min
  * wrap-color

#### View-Centric (Priority: Medium)

  * clear-drawing
  * clear-output
  * pen-erase
  * set-patch-size
  * stamp
  * stamp-erase

#### User I/O (Priority: Medium)

  * output-show
  * output-type
  * output-write
  * print
  * show
  * type
  * user-input
  * user-message
  * user-one-of
  * user-yes-or-no?
  * user-file
  * write

#### Sorcery (Priority: Low)

  * export-world
  * import-world
  * inspect
  * layout-circle
  * layout-radial
  * layout-tutte
  * new-seed
  * read-from-string
  * run
  * runresult
  * with-local-randomness

#### Extreme Stuff (Priority: Lowest)

  * ask-concurrent
  * beep
  * display
  * export-all-plots
  * export-interface
  * export-output
  * export-plot
  * export-view
  * file-at-end?
  * file-close
  * file-close-all
  * file-delete
  * file-exists?
  * file-flush
  * file-open
  * file-print
  * file-read
  * file-read-characters
  * file-read-line
  * file-show
  * file-type
  * file-write
  * hubnet-broadcast
  * hubnet-broadcast-clear-output
  * hubnet-broadcast-message
  * hubnet-clear-override
  * hubnet-clear-overrides
  * hubnet-clients-list
  * hubnet-enter-message?
  * hubnet-exit-message?
  * hubnet-fetch-message
  * hubnet-kick-all-clients
  * hubnet-kick-client
  * hubnet-message
  * hubnet-message-source
  * hubnet-message-tag
  * hubnet-message-waiting?
  * hubnet-reset
  * hubnet-reset-perspective
  * hubnet-send
  * hubnet-send-clear-output
  * hubnet-send-follow
  * hubnet-send-message
  * hubnet-send-override
  * hubnet-send-watch
  * hubnet-set-client-interface
  * import-drawing
  * import-pcolors
  * import-pcolors-rgb
  * movie-cancel
  * movie-close
  * movie-grab-interface
  * movie-grab-view
  * movie-set-frame-rate
  * movie-start
  * movie-status
  * no-display
  * set-current-directory
  * __set-line-thickness (should be removed from language, probably)
  * user-directory
  * user-new-file
  * wait
  * without-interruption