With the planned rewrite of the _RasterFrames Users' Manual_, I thought it helpful to make concrete a number of  goals and considerations.

## Title

The project is "RasterFrames". Documentation shall use the name "RasterFrames". The RasterFrames runtime is deployed in two forms: `rasterframes` (for Scala/Java/SQL-only), and `pyrasterframes` (Python). But the user should know and think of the project as one thing: RasterFrames.

## Polyglot Considerations

In terms of implementation, RasterFrames is a Scala project first. All algorithmic, data modeling, and heavy lifting, etc. should be implemented in Scala.

However, due to user base preferences, RasterFrames is primarily _deployed_ through Python. As such, documentation, examples, etc. should first be implemented in Python. Secondarily to that, SQL should be used in parallel to highlight the analyst-friendly expression of the functionality in SQL.

Thirdly, Scala developers should be encouraged to use the platform, clearly stating that the APIs are on equal footing, using consistent naming conventions, etc. and that most examples should translate almost one-to-one.


<!-- One goal I have is to not make RasterFrames only Python focused, but definitely treat Python as a first class citizen, if not the most important language for end users. To that end, I'd like the docs to use "RasterFrames" as the title (not "PyRasterFrames"), and explain that most examples will be in Python. In the future we'll see if there's a way to replicate what we do as Scala examples, but not concerned with that right now. -->