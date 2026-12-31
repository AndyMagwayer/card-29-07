# card-29-07

Open [index.html](index.html) for the standalone browser demo.

## Declare the demonstration fonts explicitly

[main.css](main.css) references Noto Sans JP for the page and MockFlowFont for taglines and descriptions. The [HTML entry](index.html) links only the local stylesheet, which contains neither an import nor font-face definitions. The body has a sans-serif fallback but the latter declarations have no explicit fallback. Test the labels on machines without those fonts installed; choose a bundled or authorized web font with a consistent fallback before adjusting text measurements.

Source-level review; browser behavior not tested.
