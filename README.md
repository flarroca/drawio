# Paths Explorer extension for draw.io

## Abstract

<img src="docs/Epc.svg" alt="epc" style="width: 100%; height: 626px;" />

<img src="docs/EpcRace.svg" alt="epc" style="width: 100%; height: 620px;" />

## About

draw.io is a configurable diagramming and whiteboarding application, jointly owned and developed by draw.io Ltd (previously named JGraph) and draw.io AG. We also run a production deployment at https://app.diagrams.net.

This is a GitHub fork of https://github.com/jgraph/drawio, just to add an extension to explore visual possible paths for the current editor diagram. 

It is just a fullscreen modal dialog with a readonly clone the current graph been edited, so users can go back and forward to validate their designs in place. Also can be used as a draw.io plugin, all the code is in PathsExplorer.js

## Background

We draw diagrams to transmit concepts visually and more quickly than text alone. Humans can often identify patterns and structure faster through vision than by reading linear texts, and because natural language can be ambiguous, a well-defined graph diagram can make relationships between concepts clearer.

But I want to go further, by adding animations to grpah diagrams, to show possible paths between nodes, task, process, etc., fllowing the relationships between them. More than [10 years ago](https://www.youtube.com/watch?v=silT_La-XJs) I was trying to demostrate Open ID autorization processes in a portal enviroment, with too many actors sending and receving messages in milliseconds, it was dificult to understand and demostrate just using text. 

By using CSS animations over a workflow diagraming tool included in the portal, I manage to get attention for demostration proposes. But to implement this initial animations, I have to configure manually the sequence of nodes, the paths to animate. Back then, this was too technical and low level for most of users. 

More than 1 year ago I increasingly observe the use of Mermaid diagrams in AI responses, to visually transmit concepts to humans. AI is good with text and Mermaid diagrams are basically text to render graph diagrams in markdown files. So a year ago I deside to apply the same animation concepts to Mermaid diagrams. I manage to identifiy and extract nodes and edges relationships form Mermaid SVG. I was able to generate possible paths automatically from Mermaid, to add animations that fllows nodes and edges perfectly over SVG.

But Mermaid diagrams tend to be simple, complex flowchart process can easily get messy and too large. So I need a tool that allow more control over complex diagrams. 5 years ago I used Mermaid for simple sequence diagrams and flowcharts, but when I need more complex arquitecture style diagrams I used draw.io as an open alternative to Visio.

One month ago in Dicember, I have time for a fancy hobby project. I was able to rapidly render a draw.io diagram in a static page and reproduce the same Mermaid animations over SVG, using almost the same JavaScript code form one year ago. Again It works perfectlly with draw.io, and now I have more control over the dimensions and complexity of diagrams. I also consider BPMN.io but It was too semantically complex. There is a tokeinzer plugin for BPMN.io, but again it feels to manual to run a bunch of tokens all at once. So I decide to skip semantics and to go further with draw.io, to create an extension to their editor.

This GitHub repository is a fork of the original draw.io editor, just to add an extension I called Path Explorer (inspired in Force Explorer). A simple modal to display the editor diagram, to animate possible paths over SVG graph, having a few safeward paramenters to walk the graph. Now I can create diagrams, explore possible paths, validate the design, and go back to the diagram editor to fix unwanted behaivours or inconsistences.

But why this problem get my atention again and agian. It is clearly a complex problem to get all reasonable paths given a graph, it is an exponential problem bastly algorithm investigation. But with proper limits I was able to demostrate visually how flow works given a graph diagram, and even more dificult to translate this animations with just text. Also because its dificult to write a AI prompt, the visual part seems to be a more human thing.   

## License

The source code in this repository is licensed under the [Apache License 2.0](LICENSE). Same license and restrictions of the original repository.

We make no copyright claim on diagrams animations you create with this software extension or plugin.

## Contributions

We accept pull requests, issues and request. But the original the project do not accept pull requests. You can try completly funcional copy of the draw.io webapp, with the Paths Explorer extension, at https://flarroca.github.io/drawio  

## Scope

draw.io is a diagramming and whiteboarding application. This repository just add an extension to explore paths of the diagram while been edited. This extension dont change the source graph, only adds animations over a clone the SVG.

## Running

- Try https://flarroca.github.io/drawio  

- Fork this repository and publish to GitHub Pages for an [editor](https://flarroca.github.io/drawio/src/main/webapp/index.html) with the Paths Explorer extension enabled by default.

## Supported Browsers

Same as https://jgraph.github.io/drawio

## Trademark

draw.io is a registered trademark of the original authors. This is just an open source extension and plugin for draw.io.