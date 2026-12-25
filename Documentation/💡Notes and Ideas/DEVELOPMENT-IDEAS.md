# DATABASE.BIM.Store development ideas

Roadmap items live only in the APK.audio root `roadmap.htm`; the code cites these.

- **The library everywhere (ROAD-3572, ROAD-3575).** The BIM part is the root data type; editors call one picker and keep no device list. Picking unplaced instances of a project waits for ROAD-3581; an IFC global id in the reference waits for ROAD-3579.
- **IFC as the interchange (ROAD-3583).** Save Model writes the part as an IFC type library beside its JSON.
- **From catalogue to bench (ROAD-3596).** The part page already asks which live devices are this part and opens their own panel.
- **Every view is a link.** Keeping state in the hash makes the store shareable and testable without a router library.
- **Pure logic apart from the DOM.** It is the reason `node --test` can hold the behaviour.
