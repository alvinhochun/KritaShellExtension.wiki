#What Features?#

What properties can we present to the user?

|                      | Thumbnail Provider | Property Handler | Icon Handler | Preview Provider |
|----------------------|--------------------|------------------|--------------|------------------|
| Static Preview       | O                  |                  |              | O#               |
| Animated Preview     |                    |                  |              | P                |
| Dimensions           |                    | O                |              |                  |
| Colorspace           |                    | PC               | P            |                  |
| Color Depth          |                    | P*               | P            |                  |
| Color Profile        |                    | PC               | P            |                  |
| Document Author Info |                    | P                |              |                  |
| Has Animation        |                    | PC               | PW           | P                |
| Animation Framerate  |                    | P                |              |                  |
| Animation Length     |                    | P                |              |                  |
| Working Time         |                    | PC               |              |                  |

Legends:
- O: Working, implemented
- P: Possible, but not implemented / needs discussion
- PC: (Only for property handler) Possible but needs custom property, won't be considered any time soon
- PW: Possible and proved doable locally
- *: Color Depth property shows total bits per pixel, not per channel like in Krita
- \#: Explorer automatically use the Thumbnail Provider for the preview when there isn't a Preview Provider, and it works