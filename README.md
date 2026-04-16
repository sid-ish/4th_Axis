4th_Axis Smart Assembly Assistant Configurator
A high-fidelity, interactive web application designed for industrial engineers to specify and customize the 4th_Axis—a motorized, vertical assembly station. This tool translates assembly line requirements (part count, weight, and volume) into hardware specifications.

🛠 Key Features
Logic-Driven Recommendations: Automatically suggests a base model (Centi, Normal, Mega, or Exa) based on parts per unit and daily throughput.

Engineering Calculator: Real-time JavaScript calculations for:

Tray Arc Width: Ensures components fit within the 40cm cylinder diameter.

Payload Capacity: Estimates maximum kg per section based on tray volume and component density.

Motor Selection: Recommends NEMA 17, 23, or 34 stepper motors based on calculated torque requirements.

Live SVG Visualization: Dynamic rendering of the three-tier cylinder that updates as you adjust slot counts.

Export Functionality: Generates a configuration manifest (PDF/TXT) and includes a lead-generation quote request system.

🏗 System Architecture
The configurator follows a 7-step guided workflow:

Assembly Profile: Throughput and operator count.

Weight Classification: Distribution of light vs. heavy components.

Display Preference: Selection from basic 16x2 LCDs to 3.5" TFT Touchscreens.

Slot Configuration: Manual override of recommended tray counts.

Summary: Deep dive into the technical specs and motor assignments.

Add-Ons: Optional hardware modules like Foot Pedals or IR Sensors.

Final Output: Review of the complete bill of materials.

🚀 Technical Stack
Frontend: HTML5, CSS3 (Custom properties, Flexbox/Grid), Vanilla JavaScript (ES6+).

Graphics: Dynamic SVG for real-time hardware visualization.

Typography: Integrated Google Fonts (Bebas Neue for industrial branding, Barlow for readability).

Calculations: Physics-based torque and volume logic embedded in the state management.

📈 Engineering Constraints
The system is designed with the following physical constraints in mind:

Cylinder Diameter: 40cm.

Base Material: 25mm Plywood.

Tray Material: 3D Printed PLA.

Sections: 3 Independent vertical rotary tiers.

📝 Usage
Simply open index.html in any modern web browser. No external dependencies or build steps are required.

Developed for the Smart Assistive Part Pick System Project.
