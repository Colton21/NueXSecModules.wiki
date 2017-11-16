As explained in the README.md, the TPC Object Container makes use of the Pandora hierarchy for grouping PFParticles together in a candidate neutrino object.

All of the 'Getter' functions listed here also have corresponding 'Setter' functions. To access the "Setter" function, simply append "Set" to the beginning of any of the functions (aside from `GetParticle` and `AddParticle`).

```c++
void AddParticle (ParticleContainer);
ParticleContainer GetParticle (int) const; //Returns a ParticleContainer object

int RunNumber     () const; //Run number is set by art
int SubRunNumber  () const; //Subrun number is also set by art
int EventNumber   () const; //Event number is set per generated neutrino object
int Index         () const; //Index gives the ID number of the TPC Object per event

int NumPFParticles  () const; //Number of pfparticles in this tpc object
int NumPFPNeutrinos () const; //Number of pfparticles int this tpc object with pfp pdg code = 12/14
//Mode is a truth object, which predicates that the TPC Object needs to be matched to a neutrino interaction
//Mode is -1 by default, meaning a cosmic or unmatched TPC Object will have -1.
int Mode            () const; //GENIE interaction mode - 0=QE,1=RES,2=DIS,3=COH,10=MEC
//Origin is telling the origin of the TPC Object - kBeamNeutrino, kCosmicRay, kUnknown
//Again, Origin is a truth object, which predicates that the TPC Object needs to be matched to a true object.
//Origin is kUnknown by default.
std::string Origin  () const;
//CCNC is also a truth object, with default -1.
int CCNC            () const; //0=CC, 1=NC

//The reconstructed pdg code for the tpc object.
//As we expect Pandora to only create TPC Objects for candidate neutrino interactions,
//this should always be 12/14
//***This is unset!***
int PFParticlePdgCode () const; 
int MCParticlePdgCode () const;

//The vertex of the TPC Object
//The pfp vertex always corresponds to the vertex Pandora created for the candidate neutrino
//The mc vertex is the simb::MCTruth object, provided there is a match to a truth object.
//Due to limitations in using the backtracker for corsika events, these should always be set
//to the default value of -999.
//***Currently mcvtx doesn't seem to be working...***

double mcVtxX  () const;
double mcVtxY  () const;
double mcVtxZ  () const;
double pfpVtxX () const;
double pfpVtxY () const;
double pfpVtxZ () const;

//***These are unset***

double Completeness () const;
double Purity       () const;

//MC Hits are not set!
//PFP hits are those reconstructed by Pandora for the corresponding planes.

int NumMCHits   () const;
int NumMCHitsU  () const;
int NumMCHitsV  () const;
int NumMCHitsW  () const;
int NumPFPHits  () const;
int NumPFPHitsU () const;
int NumPFPHitsV () const;
int NumPFPHitsW () const;

//Matched hits are currently not in use!

int NumMatchedHits  () const;
int NumMatchedHitsU () const;
int NumMatchedHitsV () const;
int NumMatchedHitsW () const;

//this helps us get a feeling of the TPC Object's topology that we reconstruct
int NPfPTracks  () const;
int NPfPShowers () const


```