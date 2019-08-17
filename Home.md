Here's the road-map for this repository (a brain-dump of topics that sound like they'd be cool additions).

- Guide: How to find out USD plugins / what about USD can be extended
- Composition Arc compare & contrast - root Prim referencing vs sublayers
- Searching USD file dependencies (without working that hard)
- Copying & re-targeting USD assets + its dependencies recursively
- Check for corruption - https://groups.google.com/forum/#!topic/usd-interest/q5D0maPTD2M
- material caching / Usd_InstanceCache / Usd_ClipCache / usdskel caching
- materials / shading
    - network forwarding
- Sdf API topics
    - Other features abstracted at the layer level include journaling (undo and redo functionality) and logging, which can be customized by subclassing SdfLayerStateDelegateBase .
        - https://graphics.pixar.com/usd/docs/api/sdf_page_front.html
- schema (with Python) 
- SdfStateDelegate
- Description:PcpPrimIndex