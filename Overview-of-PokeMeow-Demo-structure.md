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
Therefore, in `init` procedure, create the factory and do initialization:


`   

        public void init(GLAutoDrawable drawable) {
		programEdge = GLSLProgram.CompileProgram(edgeProgramSrc);
        programNode = GLSLProgram.CompileProgram(nodeProgramSrc);

        gshaderParam = new pmShaderParams(gl4, programEdge);
        gshaderParamNode = new pmShaderParams(gl4, programNode);

        edgeList = new ArrayList();
        nodeList = new ArrayList();
        nodeFactory = new pmNodeShapeFactory(gl4);
        edgeFactory = new pmEdgeFactory(gl4);
        NodeEdgeMap = new HashMap<>();}



` 

And when add new events are triggered, for example, use mousePress to trigger, then use factory to create objects.

```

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

```
In **display** procedure, simply use draw node and edge list to get the view:

```


    public void display(GLAutoDrawable drawable) {
        gl4.glUseProgram(programEdge);
        gl4.glClear(GL4.GL_DEPTH_BUFFER_BIT | GL4.GL_COLOR_BUFFER_BIT);
        for (int i=0;i<numOfEdges;i++)
            edgeFactory.drawEdge(edgeList.get(i),gshaderParam);
       gl4.glUseProgram(programNode);
        for (int j=0;j<numOfNodes;j++)
            nodeFactory.drawNode(gl4, nodeList.get(j), gshaderParamNode, true);
    }


```

You may want to read the source code referred in this page [drawNodeAndEdgeDemo](https://github.com/ZhangMenghe/PokeMeow-Renderer/blob/master/src/main/java/org/cytoscape/pokemeow/internal/SampleUsage/drawNodeAndEdgeDemo.java)