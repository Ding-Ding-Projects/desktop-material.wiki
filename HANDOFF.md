# Startup repair documentation handoff

The new Windows startup repair article mirrors the application guide for source
`58e628b62f61b5f9c1a24ce973a484f740bb283a`. It describes the TypeScript parser,
native build-input removal, quotation and Unicode behavior, focused regressions,
and sequential production compiler route.

Home and Developer Guide retain their existing content and add links to that
article. The application README revamp is preserved in
`c611da91dc5aa3581343d9acad7641370ab1f6b1` on its task branch. The live application
producer remains pinned to the earlier source until its build settles.

Wiki `master` remains the platform publication branch. Publish and verify the
same completed documentation on `main`, then check the actual rendered wiki
article and navigation. No wiki files, branches or history are deletion targets.

Source checks passed; complete local root build, corrected Squirrel package,
installed startup and existing-profile acceptance are still pending in the
application task. The private baseline reproduction and its owned process
teardown are verified separately and are not corrected-candidate acceptance.
