---
document_type: product_acceptance_specification
owner: David
department: Product / QA / Service
version: 2.0
status: active
last_reviewed: 2026-04-14
---

# Product Acceptance Specification

---

# 1. Product Master Data

Product Identification

	Customer facing data
	    Commercial Name
	        Full sales / customer-facing name   / Brick/Ultra mm.
	    Model Number
	        Example: EXP1.27SPT-IF-1920x1080   *Syntax genereret automatisk fra data nedunder OBS - Vi mangler Pixel Str. på kabinet - EXP-PixelPitch-Surface-Indoor/Outdoor-Front_back_Service-Cabinet_Resolution*
	    Production Number
	        Expromo production number *opportunity/project number + 5 tal + hvordan styrer vi forskellige skærme for den samme purchase.*
	    Serial Number
	        Unique serial [[Serial Number Creation]]

	Factory data
		Batch Number #
	        Manufacturing batch
	    Factory #EXP
	        Manufacturers name 
	    Origina product model #FQI
		    Manufacturers product name
	    Country of Origin #EXP
	        IOC standard
	    Year of Manufacture
	        YYYY/MM/DD #FQI (Year is enough)

---

# 2. Mechanical Properties

## 2.1 Cabinet Properties
	Cabinet
	    Width (mm)
	    Height (mm)
	    Depth (mm)
	
	Pixel Resolution *Cabinet*
		Horizontal
		Vertical

	Pixel Pitch
		Minimum 2 decimal numbers.

	Surface Area (sqm)
		Cabinet Area (automatic, Width X Height)
		Total sqm *Redundant*
	
	Weight
	    Net Weight (kg)
		    Cabinet without electronics Weight (kg)
		Gross Weight (kg)
	    Packaging Weight (kg)
	    
	
	Ingress Protection
	    Front IP Rating
	    Back IP Rating

## 2.2 Module Properties
	Module
	    Width (mm)
	    Height (mm)

    Pixel Packaging
        COB / MIP / SMD / DIP / COG

    Surface Protection
	    Yes / No 
		    HOB/GOB
	    
    Mask
        Yes / No

## 2.3 Environmental Information
	Packaging Material Weight
	    Wood (g)
	    Cardboard (g)
	    Plastic (g)

---

# 3. Electrical Properties
	
	Primary side
	    Voltage AC (VAC)
	    Frequency (Hz)
	
	Power Supply
		PSU Model - Integrated or specify model with part number 
		    Specification sheet mandatory for non-integrated PSU.

	Power Consumption / Confirm Stb vs Blackout
	    Blackout (W)
	    50% White (W)
	    100% White (W)
	    Standby (W)
	
	Connectors
	    Power Connector 
		    Number of connectors: (In/Out Situation)
	        Type - Powercon, Neutrik, Seatronic, 8Tal, Apparat and so on + model number
	        Manufacturer Model
	        Location - Inside/Outside 

    Signal Connector from controller 
        Type - Flat/RJ45 
        Manufacturer Model / Specify model for Rental use (Neutrik and so on)
 
	   Signal Connector internal  
        Type - Flat/RJ45 
        Manufacturer Model / Specify model for Rental use (Neutrik and so on)

    EMC Class
        A / B based on EN55032 (CISPR 32)

---

# 4. Hardware Electronics

	Sending Card (Only if AIO)
	    Model
	
	Receiving Card
	    Model
	    Firmware Version (Specify according to .NCP file)
	
	HUB Board
	    Model
	    Type
	
	LED Module Electronics
	    IC Driver
	    Memory on Module
	        Yes / No
	
	Safety Tether
	        Yes / No

---

# 5. Optical & Display Performance
	
	Display Performance
	    Brightness
	        Uncalibrated (nits)
	        Calibrated (nits)
	
	    Color Temperature (K)
	
	    Refresh Rate (Hz)
	
	    Scan Division
	
	Frame Rate Support
	    23.98–60 Hz - 50Hz/60Hz adaptive frame rate support mandatory.
	    61–120 Hz
	    121–240 Hz
	
	Color Correction  
	
		Original Gamut  
			Red - Brightness; Cx; Cy  
			Green - Brightness; Cx; Cy  
			Blue - Brightness; Cx; Cy  
			White - Brightness; Cx; Cy  
			
		Target Gamut
			Rec.709 - Confirmation needed
			 
		Precise Grayscale
			Yes / No
	
	Calibration
	    Enabled
	        Yes / No
	
	    Calibration Level
	        Brightness
	        Chroma & Brightness
	        Full Grayscale
	        Low Grayscale
		Thermal Compensation feature
		    Yes / No
	

---

# 6. Inventory & Logistics
	
	Stock
		Installation Location 
			IOC country code
	    Quantity (pcs)
	    Repair Parts Location
	    ETA
	    Warehouse Location for product (Reol B/24)
	
	Warehouse Notes
	    Remarks

---

# 7. Service & Spare Parts
### ML & VIJO have to talk about it together.
	Spare Parts
	    Module Quantity
	    PSU Quantity
	    PDU Quantity
	    Receiving Card Quantity
	    HUB Quantity

	Warranty
	    Period
	    Expiry Date
