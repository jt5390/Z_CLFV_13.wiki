15/02/2017: Added Model File Z_MUE_UFO. This contains the SM Model File (SM.fr) with a Simple Extension (Z_mue_v1.fr) that adds a term couples Z-boson to electron and muon (via coupling gZmu).

[Make Sherpa read UFO model](page-generate-model)

19/02/2017: instruction on how to use docker and rivet with the basis analysis.
 1. For docker instructions and download https://rivet.hepforge.org/trac/wiki/Docker
 2. mkdir Analysis
 3. cd Analysis
 4. get rivet running in /Analysis: docker run -it --rm hepstore/rivet:2.5.3 bash
 5. download basis analysis: https://www.hepforge.org/downloads/rivet/MC_ZMUE.cc 
 6. download Ztautau background: https://www.hepforge.org/downloads/rivet/Ztautau_mue_100k.hepmc.gz
 7. compile Analysis: rivet-buildplugin RivetMyAnalyses.so MC_ZMUE.cc 
 8. list analysis: rivet --list-analyses --analysis-path=$PWD
 9. Run analysis: gunzip -c Ztautau_mue_100k.hepmc.gz | rivet -a MC_ZMUE --analysis-path=$PWD


