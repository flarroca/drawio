# Paths Explorer extension for draw.io

## Abstract

<div style="width: 444px; height: 311.5px; overflow: hidden;">
   <img src="docs/Epc.svg" alt="epc" style="width: 888px; height: 623px; transform: scale(0.5); transform-origin: top left;" />
</div>
<div style="width: 444px; height: 311.5px; overflow: hidden;">
   <img src="docs/EpcRace.svg" alt="epc" style="width: 888px; height: 623px; transform: scale(0.5); transform-origin: top left;" />
</div>

## About

draw.io is a configurable diagramming and whiteboarding application, jointly owned and developed by draw.io Ltd (previously named JGraph) and draw.io AG. 

This is a GitHub fork of https://github.com/jgraph/drawio, just to add an extension to explore visual possible paths for the current diagram editor. 

It is just a fullscreen modal dialog with a readonly clone the current graph been edited, so users can go back and forward to validate their designs in place. Also can be used as a draw.io plugin, all the code is in PathsExplorer.js

## Background

We draw diagrams to comunicate concepts visually and more quickly than text alone. Humans can often identify patterns and structure faster through vision than by reading linear texts, and because natural language can be ambiguous, a well-defined graph diagram can make relationships between concepts clearer.

But I want to go further, by adding animations to graph diagrams, to show possible paths between nodes, task, process, etc., following the relationships between them, to stress limits.

More than [10 years ago](https://www.youtube.com/watch?v=silT_La-XJs) I was trying to demostrate Open ID autorization processes in a portal enviroment, with many actors sending and receving messages in milliseconds, it was dificult to comunicate and demostrate the concepts just using text.

{OpenId Connect image capture from video} {Next Diagram Play video extract}

By using CSS animations over a workflow diagraming tool included in the portal, I manage to get attention for demostration proposes. But to implement this initial animations, I have to configure manually the paths to animate. Back then, that was  complex for a usable tool for most of users, and the portal itself was changing major versions.

5 years ago, I use Mermaid for simple and rapid sequence diagrams and flowcharts, but when I need more complex architecture style diagrams I use draw.io as an open alternative to Visio.

More than 1 year ago, I increasingly observe the use of Mermaid diagrams in AI responses, to visually transmit concepts to humans. AI is good with text, and Mermaid diagrams are esentially text, to render graph diagrams as SVG in Markdown files. 

So a year ago in January 2026, I deside to apply the same animation concepts to Mermaid diagrams. I manage to identifiy and extract nodes and edges relationships form Mermaid SVG. In few hours, I was able to generate possible paths automatically from Mermaid, adding animations that follows nodes and edges perfectly over SVG.

{mermaid dots SVG}

However, Mermaid diagrams tend to be simple. When it comes to complex flowcharts or processes, Mermaid can easily become chaotic and overly extensive, making it difficult to convey concepts clearly. For this reason, I need a tool that offers greater control over complex diagrams.

A month ago, in December 2026, I had time for a fancy project. I was able to rapidly render a draw.io diagram in a static page and reproduce the same animations over SVG, using almost the same Mermaid JavaScript code form one year ago. Again It works perfectly with draw.io, and I now have greater control over the dimensions and complexity of the diagrams.

{Drawio Dot SVG}

I also considerd BPMN.io, but It is semantically complex and strict. There is a tokeinzer plugin for BPMN.io, but again, it feels complex and require constant manual configuration, to rapidly run a bunch of tokens all at once, just to validate the design. So I decide to skip semantics and to go deeper with draw.io, to create an extension to their editor.

But why does this problem capture my attention time and again? It is, clearly, a complex problem, finding reasonable paths within a graph. It is a problem of an exponential nature, one that has been extensively studied, with well-defined proven algorithms.

By using appropriate limits, I can visually demonstrate how flows work on a diagrams. It was difficult to convey these animations using only text. Furthermore, given that I struggled to craft an AI prompt precise enough to yield consistent results, it seems that, for now, the visual component is a humab characteristic.

This GitHub repository is a fork of the original draw.io editor, just to add an extension called Path Explorer, inspired in draw.io's Force Explorer. A simple modal to display the current editor diagram, to animate possible paths over a SVG graph, with simple safeward paramenters to limit graph walks. Now I can create diagrams, explore possible paths, validate the design, and go back to the diagram editor to fix unwanted behaivours or inconsistences.

## Limited use of AI

I limited the use of AI in this project because it was too visual to describe with just text prompts. AI drift a lot on the animation part, generate messy alrgorithms as refinament is needed. Especifically because I want to avoid endless back and forward with AI code agents. I have some previous experience, so to be usefull, this project have to be simple and deterministic as much as possible.

In this project I used AI code agents just to create the initial fullscreen dialog for draw.io, see branch `simple`, which is basically a copy of draw.io's Force Explorer. Just to speed the initial integration with draw.io editor, to be able to focus more in the animation problem.

From there, the rest was programed by me, using concepts and code from pre AI era, respecting draw.io legacy programing style. I also use AI chats to learn on SVG SMIL animations, since the original code uses CSS animations.

After implementing the main animation features and algorithms, I use AI code agents just to copy the zoom feature, add a simple static legend box, also to copy the outline window. Again the code generated by AI was isolated in the `simple` branch, to avoid endless messy code.

## License

Since this is a fork, the source code in this repository is also licensed under the [Apache License 2.0](LICENSE), same license and restrictions of the original repository.

I make no copyright claim on diagrams animations you create with this software extension or plugin.

## Contributions

I accept pull requests, issues and all kind of contributions. I especially interested in complex graph diagram, with loops and specific graph issues, to expand test cases. Aims to address practical needs for visualizing processes and workflows, that are difficult to express through text alone.

But the original draw.io project do not accept pull requests. You can try instead completly funcional copy of the draw.io webapp, with the Paths Explorer extension, at https://flarroca.github.io/drawio  

## Scope

draw.io is a diagramming and whiteboarding application. This repository just add an extension to explore paths of the diagram while been edited. This extension do not change the source graph, only adds animation and stats over a clone of the grpah.

## Running

- Try first https://flarroca.github.io/drawio  

- Fork this repository and publish the webapp to GitHub Pages for an [editor](https://github.com/flarroca/drawio/blob/extension/src/main/webapp/index.html), the Paths Explorer extension will be enabled by default.

- For the plugin version, look at the `plugin` branch.

## Supported Browsers

Same as https://jgraph.github.io/drawio

## Trademark

draw.io is a registered trademark of the original authors. This is just an open source extension and plugin for draw.io.