<img 
  src="https://github.com/PrideLab/PRIDE-PPPAR/blob/master/doc/PRIDE.png" 
/>

**<p align="center">Multi-GNSS Precise Point Positioning with Ambiguity Resolution**</p>

**<p align="center">by**</p>

**<p align="center">PRIDELab**</p>


***
## Getting Started

* [Introduction](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Introduction)
	* [Acknowledge](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Introduction#acknowledge)
    * [Features](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Introduction#features)
    * [Contact Us](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Introduction#contact-us)
* [Fundamentals](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals)
	* [Mathematical model of PPP](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#mathematical-model-of-ppp)
    * [Error correction of PPP](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#error-correction-of-ppp)
		* [Errors related to satellites](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#errors-related-to-satellites)
		* [Errors related to signal propagation path](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#errors-related-to-signal-propagation-path)
		* [Errors related to receivers and stations](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#errors-related-to-receivers-and-stations)
    * [Undifferenced ambiguity resolution](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#undifferenced-ambiguity-resolution)
		* [Integer clock model and decoupled clock model](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#1-integer-clock-model-and-decoupled-clock-model)
		* [UPD model](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#2-upd-model)
		* [Phase clock/bias model](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Fundamentals#3-phase-clockbias-model)
* [Program structure and algorithm](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm)
    * [Program structure](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#program-structure)
    * [Modules of PRIDE PPP-AR](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#modules-of-pride-ppp-ar)
    * [pdp3 batch script](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#pdp3-batch-script)
    * [Algorithms for each module](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#algorithms-for-each-module)
		* [spp](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#spp)
		* [otl](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#otl)
		* [mhm](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#mhm)
		* [tedit](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#tedit)
		* [lsq](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#lsq)
		* [redig](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#redig)
		* [arsig](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Program-structure-and-algorithm#arsig)
* [Technical Aspects](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects)
	* [System Requirements](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#user-requirements)
		* [User Requirements](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#user-requirements)
		* [License](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#license)
    * [Installation Guide](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#installation-guide)
		* [Structures of PRIDE PPP-AR](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#structures-of-pride-ppp-ar)
		* [Installation and validation](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#installation-and-validation)
    * [File Specifications](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#file-specifications)
		* [Solution Files](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#solution-files)
		* [Usage of result data processing scripts/programs](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#usage-of-result-data-processing-scriptsprograms)
		* [Table Files](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#table-files)
    * [Quick Start and Program Execution](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#quick-start-and-program-execution)
		* [Usage of pdp3](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#usage-of-pdp3)
		* [Configuration file](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#configuration-file)
		* [General operation steps](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#general-operation-steps)
		* [Processing Examples](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Technical-Aspects#processing-examples)
* [PRIDE PPP‐AR for GUI](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI)
	* [Overview](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#overview)
		* [The difference between the GUI version and the CUI version](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#the-difference-between-the-gui-version-and-the-cui-version)
		* [Software Introduction](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#software-introduction)
		* [Software features](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#software-features)
		* [Software main interface](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#software-main-interface)
	* [Software Operation Steps](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#software-operation-steps)
    * [Options](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#options)
		* [General Options](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#general-options)
		* [Products options](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#products-options)
		* [Atmosphere options](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#atmosphere-options)
		* [Ambiguity options](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#ambiguity-options)
		* [Station options](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#ambiguity-options)
		* [Other functions](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#other-functions)
	* [Plotting](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#plotting)
		* [Main plotting window](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#main-plotting-window)
		* [Plotting methods](https://github.com/PrideLab/PRIDE-PPPAR/wiki/PRIDE-PPP%E2%80%90AR-for-GUI#plotting-methods)

## Appendix

* [Required external files](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Appendix-A.-Required-external-files)
* [Typical examples](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Appendix-B.-Typical-examples)
* [GPS data processing when SA is on](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Appendix-C.-GPS-data-processing-when-SA-is-on)
* [Instruction on DOCB in WUM Rapid products](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Appendix-D.-Instruction-on-DOCB-in-WUM-Rapid-products)

## Information

* [Change Log](https://github.com/PrideLab/PRIDE-PPPAR/blob/master/CHANGELOG.md)
* [Version modifications](https://github.com/PrideLab/PRIDE-PPPAR/wiki/Version-modifications)

## Communication

* [Submit an issue](https://github.com/PrideLab/PRIDE-PPPAR/issues)

