# Creating and running a function on the Rebar Target

As of Rebar 0.1.1, Rebar supports executing functions on the Rebar Target (not on the default target that LabVIEW NXG adds VIs to). Here's how to get started with creating and running functions on this target.

0. Ensure that the Rebar Target and Output Node [feature toggles are enabled](EnableFeatureToggles.md), if they still exist.

1. Create a new project in LabVIEW NXG

2. Open the SystemDesigner from the Files pane, and switch to Design view.

3. Find the Rebar palette category, and drop a Rebar Device onto the design canvas.

[[img/rebar-target-palette.png|alt=Rebar Target palette]]

4. On the Rebar Device Target, click Software and add a new Application.

[[img/add-rebar-target-application.png|alt=Add Rebar Target application]]

5. From the Files pane, right-click the application and add a new Rebar Function. (There is currently a bug that disallows adding a Rebar Function to the application from other parts of the UI.

6. On the function diagram, drop an Integer Constant and an Output node and wire them together.

[[img/simple-rebar-function.PNG]]

7. Open Tool Launcher from the View menu. From the Tool Launcher, open the Output pane.

8. Click the Run button on the function diagram. You should see a message saying "Output: " and the numeric value in the Integer Constant.

[[img/output.PNG]]