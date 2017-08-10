# How to get Demos
* All the demos in PokeMeow now are provided as in SampleUsage folder. You can simply change 
 `final xxxDemo demo = new xxxDemo();` to display a demo.
* all `xxxDemo.java` are inherited from ``Demo.java``, where `Demo` is same to `Viewport.java` in previous work. The relationship is:
`GLEventListener`  `MouseListener`--> `Demo`  --> `drawNodeAndEdgeDemo`  `drawNodesDemo`.... `drawLineDemo`

----------------
# What's the main procedure?
As defined in GLEventListener
1. **init**: immediately after the OpenGL context is initialized.
             If there exists a list of the nodes and their corresponding attributes. Objects could be initialized here.
2. **display**: called every frame. Or invoked when the GLJPanel needs to be redrawn. Only repainted when contents changed.
3. **reshape**: called when window should be resized.
4. **dispose**: signals the listener to perform the release of all OpenGL resources per each GLContext

To dynamically add objects inside render loop as triggered, (in demos, I use mouse click trigger).The procedure is:
EventListener catch event -> change contents(eg. add node to drawList) -> next renderloop update

# How to DYNAMICALLY create primitives with PokeMeow
pmNodeShapeFactory,pmEdgeFactory,pmLineFactory and pmArrowShapeFactory are defined as the entrance to create Node, Edge(line+src/dest arrow), line, arrow.
For example, a Rectangle node could either be created:
node = new pmRectangleNodeShape(gl)
or nodeFactory.createNode(pmNodeShapeFactory.SHAPE_RECTANGLE);
Similar to edge/line/arrow.
The pseudo-Code is:
`  
public void mousePressed(MouseEvent e) {  

	if(e.createNodeTriggered){   
		node = nodeFactory.createNode(NodeShape)  
		node.setOrigin(Origin)  
		node.setColor(colorInfo)
		node.setScale(scale)
		NodeList.add(node)
	}
	if(e.createEdgeTrigger){
		edge = edgeFactory.creaeEdge(lineShape, lineCurveType,src,dest))
        edge.setColor(colorInfo)
        edgeList.add(edge)
	}}  
  
`
