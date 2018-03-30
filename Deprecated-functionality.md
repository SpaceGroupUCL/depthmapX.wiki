### Dead code that has been removed but could be useful:

* Depthmap seems to have had the option to create evolving agents:
  * QGraphDoc::OnEvoAgent <sup>[e985a51]</sup>

* Bin display for debugging purposes:
  * QGraphDoc::OnBinDisplay() <sup>[e985a51]</sup>
  * QGraphDoc::OnShowBinDistances() <sup>[e985a51]</sup>
  * CMSCommunicator::BINDISPLAY <sup>[e985a51]</sup>

* Gates:
  * QGraphDoc::OnAddGate() <sup>[e985a51]</sup>
  * MetaGraph::convertPointsToShape() <sup>[e985a51]</sup>

* MIF export function:
  * QGraphDoc::OnMagiMif() <sup>[e985a51]</sup>

* Red button tests the rapid agent program (sic):
  * QGraphDoc::OnRedButton() <sup>[e985a51]</sup>

* Buffering type function, just for points for the time being (sic):
  * ShapeMap::withinRadius(const Point2f& pt, double radius, std::vector<int>& bufferset) <sup>[e985a51]</sup>

* Axial: Remove all links:
  * QGraphDoc::OnToolsAxialClearLinks() <sup>[89f3c62]</sup>

* Show text in the map:
  * QGraphDoc::OnViewShowText() <sup>[89f3c62]</sup>

* Get the first crossing point of lines with lines... (sic)
  * SpacePixel::getFirstCrossingPoint() <sup>[89f3c62]</sup>

* Switch the layout direction:
  * MainWindow::switchLayoutDirection() <sup>[2272aaa]</sup>

* Zoom to selection

* Import lines/points as shapemap (instead of as drawing layer)
  * MetaGraph::importLinesAsShapeMap() <sup>[2272aaa]</sup>
  * MetaGraph::importPointsAsShapeMap() <sup>[2272aaa]</sup>
