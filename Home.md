Game

players: List<Player>
vertices: Set<Vertex>
resources: Set<Resource>



Player
    -Colony (Interface)
        -Settlement (7)
            -loc: Vertex
        -City (4)
            -loc: Vertex

    -Road (15)
        -locA: Vertex
        -locB: Vertex

	-Hand




Vertex
    -id: int
    -loc: Point
    -resources: Set<Resource>
    -edgesTo: Set<Vertex>
    -port: Port


Resource
    -id: char
    -loc: Point
    -vertices: Set<Vertex>
    -type: enum
    -collectNumber: int

Robber
    -resource: Resource




Deck
-Cards







check if can place a Settlement in a spot
-get vertex clicked
    -is it empty?
    -get vertexes it has edges edges to - are they empty?


