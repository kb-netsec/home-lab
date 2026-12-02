Start a lab 
containerlab deploy -t <path>

Stop a lab
containerlab destroy -t <path>

See what labs are running 
containerlab inspect


Run containerlab graph -t <path/to/topo.clab.yml> to view the graph in your browser (default port 50080). ⁠
This view allows you to manually rearrange nodes and inspect live data if the lab is running. ⁠
Alternative Formats — You can export the topology to other formats without starting a web server:

Draw.io: Run containerlab graph --drawio to generate a .drawio file for import into diagramming tools. ⁠
Graphviz: Run containerlab graph --dot to generate a .dot file for Graphviz visualization. ⁠
Mermaid: Run containerlab graph --mermaid to output a Mermaid diagram for Markdown documentation. ⁠
