```python

from pyswmm import Model

model = Model(name="Example project", units=model.UNITS_CMS)
t1 = model.add_tank(name='Main Tank 1', x=0, y=0, z=10.2)
n1 = model.add_node(name='n1', x=100, y=100, z=8)
e1 = model.add_edge(t1, n1, name='Main pipe', diameter=0.5, n=0.013)

with model.run():
   pass
```