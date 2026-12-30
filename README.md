# Paths Explorer extension for draw.io

## Abstract

<img src="docs/Epc.svg" alt="epc" style="width: 902px; height: 626px;" />

<img src="docs/EpcRace.svg" alt="epc" style="width: 100%; height: 620px;" />

## About

draw.io is a configurable diagramming and whiteboarding application, jointly owned and developed by draw.io Ltd (previously named JGraph) and draw.io AG. 

This is a GitHub fork of https://github.com/jgraph/drawio, just to add an extension to explore visual possible paths for the current diagram editor. 

It is just a fullscreen modal dialog with a readonly clone the current graph been edited, so users can go back and forward to validate their designs in place. Also can be used as a draw.io plugin, all the code is in PathsExplorer.js

## Background

We draw diagrams to comunicate concepts visually and more quickly than text alone. Humans can often identify patterns and structure faster through vision than by reading linear texts, and because natural language can be ambiguous, a well-defined graph diagram can make relationships between concepts clearer.

But I want to go further, by adding animations to grpah diagrams, to show possible paths between nodes, task, process, etc., following the relationships between them, to stress limits.

More than [10 years ago](https://www.youtube.com/watch?v=silT_La-XJs) I was trying to demostrate Open ID autorization processes in a portal enviroment, with too many actors sending and receving messages in milliseconds, it was dificult just using text to comunicate and demostrate the concepts.

{OpenId Connect image capture from video} {Next Diagram Play video extract}

By using CSS animations over a workflow diagraming tool included in the portal, I manage to get attention for demostration proposes. But to implement this initial animations, I have to configure manually the paths to animate. Back then, that was too complex for a usable tool for most of users, and the portal itself was changing major versions.

5 years ago. I use Mermaid for simple and rapid sequence diagrams and flowcharts, but when I need more complex arquitecture style diagrams I used draw.io as an open alternative to Visio.

More than 1 year ago, I increasingly observe the use of Mermaid diagrams in AI responses, to visually transmit concepts to humans. AI is good with text and Mermaid diagrams are basically, text to render graph diagrams as SVG in markdown files. 

So a year ago in January 2026, I deside to apply the same animation concepts to Mermaid diagrams. I manage to identifiy and extract nodes and edges relationships form Mermaid SVG. In few hours, I was able to generate possible paths automatically from Mermaid, adding animations that follows nodes and edges perfectly over SVG.

{mermaid dots SVG}

But Mermaid diagrams tend to be simple. For complex flowchart and process, Mermaid can easily get messy and too large. So I need a tool that allow more control over complex diagrams. 

One month ago in Dicember 2026, I have time for a fancy project. I was able to rapidly render a draw.io diagram in a static page and reproduce the same Mermaid animations over SVG, using almost the same Mermaid JavaScript code form one year ago.  Again It works perfectlly with draw.io, and now I have more control over the dimensions and complexity of diagrams.

{Drawio Dot SVG}

I also consider BPMN.io, but It is semantically complex and strict. There is a tokeinzer plugin for BPMN.io, but again it feels complex and manual dependant, to rapidly run a bunch of tokens all at once. So I decide to skip semantics and to go deep with draw.io, to create an extension to their editor.

But why this problem get my atention again and agian. It is clearly a complex problem to get reasonable paths given a graph. It is an exponential problem, bastly investigated, with well defined and proben algorithms. 

With proper limits, I was able to demostrate visually how flow works given a graph diagram. It was dificult to comunicate this animations with just text. Also because its was dificult for me to write a proper AI prompt to get reasonable results, the visual part seems to be a more human thing.   

This GitHub repository is a fork of the original draw.io editor, just to add an extension I called Path Explorer, inspired in Force Explorer. A simple modal to display the editor diagram, to animate possible paths over SVG graph, simple safeward paramenters to limit graph walk. Now I can create diagrams, explore possible paths, validate the design, and go back to the diagram editor to fix unwanted behaivours or inconsistences.

## Limited use of AI

I limit the use of AI in this project because it was too visual to describe with just text prompts. AI drift a lot on the animation parts, generate messy alrgorithms as refinament is needed. Especifically because I want to avoid constant back and forward with AI code agents. I have some previous experience, this project have to be simple and deterministic to be  usefull. 

In this project I used AI code agents just to create the initial fullscreen dialog for draw.io, see branch `simple`, which is basically a copy of draw.io Force Explorer. Just to speed the initial integration with draw.io editor, to be able to focus more in the animation problem.

From there, the rest was programed by me, using concepts and code from pre AI era, respecting draw.io legacy programing style. I also use AI chats to learn on SVG SMIL animations, since the original code uses CSS animations.

After implementing the main animation features and algorithms, I use AI code agents just to copy the zoom feature, add simple static legend box and copy the outline window. Again the code generated by AI was isolated in the `simple` branch.

## License

Since this is a fork, the source code in this repository is also licensed under the [Apache License 2.0](LICENSE), same license and restrictions of the original repository.

I make no copyright claim on diagrams animations you create with this software extension or plugin.

## Contributions

I accept pull requests, issues and all kind of contributions. I specialy intereted in complex graph diagrms, with loops and specific grpah issues. To solve practical process and workflow visualizations needs, that are dificult to express just with text.

But the original draw.io project do not accept pull requests. You can try instead completly funcional copy of the draw.io webapp, with the Paths Explorer extension, at https://flarroca.github.io/drawio  

## Scope

draw.io is a diagramming and whiteboarding application. This repository just add an extension to explore paths of the diagram while been edited. This extension do not change the source graph, only adds animation and stats over a clone of the grpah.

## Running

- Try first https://flarroca.github.io/drawio  

- Fork this repository and publish to GitHub Pages for an [editor](https://github.com/flarroca/drawio/blob/extension/src/main/webapp/index.html), the Paths Explorer extension is enabled by default.

- For the plugin version, look at the `plugin` branch.

## Supported Browsers

Same as https://jgraph.github.io/drawio

## Trademark

draw.io is a registered trademark of the original authors. This is just an open source extension and plugin for draw.io.