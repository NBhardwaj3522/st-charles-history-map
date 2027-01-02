# St. Charles, year by year

An interactive 3D history map of downtown St. Charles, Illinois, from 1834 to 2026, with 63 landmarks and historic houses. Take a flyover, ride the trolley tour, hunt for hidden things, and compare the town with old postcards and the 1923 fire insurance map.

The buildings were modeled and shaded in Blender. `tex/town.bin` holds the models, and the other files in `tex` hold the brick, stone, roof, leaf and sky pictures. Most facades are an artist's impression.

It is one page with no build step. Serve the folder with any web server, for example `python3 -m http.server`, and open `index.html`. Three.js and the fonts load from the web.

## Sources

- St. Charles History Museum, [Historic Walking Tour](https://www.stcmuseum.org/historicwalkingtour)
- City of St. Charles historic district records
- 1923 Sanborn fire insurance map, Library of Congress
- Sky lighting from Poly Haven (CC0), by way of pmndrs/assets
- Postcards from Wikimedia Commons, marked public domain there

This is a concept model, not an official museum product, and it is not to scale. Many of the houses are private homes, so please enjoy them from the sidewalk.
