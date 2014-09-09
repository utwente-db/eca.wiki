In https://github.com/utwente-db/eca/wiki/User-manual:-The-ECA-Python-extension[The ECA Python extension] we only saw the 'bare' ECA language. We didn't see anything related to visualization. Creating a visualization requires three parts:

. A web page with a layout with _place holders_
. Instantiation of the place holders with _blocks_
. Dynamic updating of the blocks

A _block_ is an active visualization element such as a chart, a word cloud, or a list of tweets. Blocks are rectangular in shape and can be positioned in any way supported by HTML, typically in a grid-like layout. For this purpose, we included a CSS-file providing easy to use grid positioning following the _960 Grid System_.

*_Note:_ The ECA rule engine does not work correctly with Internet Explorer. FireFox, Chrome, and Safari should work fine* (see https://github.com/utwente-db/eca/wiki/Installation-instructions#prerequisites[Prerequisites]).