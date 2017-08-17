|Game||
|-|-|
| _players_ | List<Player> |
| _vertices_ | Set<Vertex> |
| _resources_ | Set<Resource> |

|Player||
|-|-|
| _settlements (7)_ | Set<Settlement> |
| _cities (4)_ | Set<City> |
| _roads (15)_ | Set<Road> |
| _hand_ | List< Card<Resource> > |
| _devCards_ | List< Card<Development> > |

|_Colony_|  | |
|-|-|-|
| __Settlement__ | _loc_ | Vertex |
| __City__ | _loc_ | Vertex |

|Vertex||
|-|-|
| _id_ | int |
| _loc_ | Point |
| _resources_ | Set<Resource> |
| _edgesTo_ | Set<Vertex> |
| _port_ | Port |

|Resource||
|-|-|
| _id_ | char |
| _loc_ | Point |
| _vertices_ | Set<Vertex> |
| _type_ | enum |
| _trigger_ | int |

|Robber||
|-|-|
| _resource_ | Resource |

|Deck||
|-|-|
| _cards_ | OrderedSet< Card<Development> > |

[back to Wiki Home](https://github.com/caseyvangroll/settlers-of-catan/wiki)