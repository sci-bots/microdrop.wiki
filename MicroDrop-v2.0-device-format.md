**WIP** Write description of MicroDrop v2.0 device file format.


-----------------------------------

# MicroDrop v2.0 device specification

Requirement levels in this document are defined according to [International Engineering Task Force RFC 2119][rfc-2119].

1. A device file **MUST** be a valid [Inkscape][inkscape] [Scalable Vector Graphic file][svg].

2. A device file **MUST** include **at least** a **layer** named `"Device"`.

3. The **"Device" layer** of the device file **MAY** include one or more [`svg:path`][path] or [`svg:polygon`][polygon] elements.

5. The device file **MAY** include a **layer** named `"Connections"` containing **ONLY** zero or more [`svg:line`][line] or [`svg:path`][path] elements.  The two end-points of each [`svg:line`][line] element in the **"Connections"** layer **MUST** overlap two **distinct** [`svg:path`][path] or [`svg:polygon`][polygon] elements in the **"Device"** layer, indicating that the two corresponding elements are *"connected"*.

6. Two **distinct** [`svg:path`][path] or [`svg:polygon`][polygon] elements in the **"Device"** layer are connected **iff** it is possible for a droplet to move between the respective electrodes on a fabricated DMF chip.

7. Layers and groups in the device file **MUST NOT** include a [`transform`][svg-transform] attribute.

8. All `svg:path` elements **MUST** use **absolute** (i.e., upper-case) [commands][svg-path-commands].

## Notes

To ensure requirement **(4)** is met, see the instructions in the [[User-guide|User-guide#importing-a-new-dmf-device]].


[inkscape]: https://inkscape.org/en/
[svg]: https://en.wikipedia.org/wiki/Scalable_Vector_Graphics
[svg-1.1]: https://www.w3.org/TR/2003/REC-SVG11-20030114/
[rfc-2119]: https://www.ietf.org/rfc/rfc2119.txt
[path]: https://developer.mozilla.org/en/docs/Web/SVG/Element/path
[polygon]: https://developer.mozilla.org/en/docs/Web/SVG/Element/polygon
[line]: https://developer.mozilla.org/en/docs/Web/SVG/Element/line
[svg-path-d]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/d
[svg-transform]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/transform
[svg-path-commands]: https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/d#Path_commands