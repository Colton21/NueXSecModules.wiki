As explained in the README.md, the TPC Object Container makes use of the Pandora hierarchy for grouping PFParticles together in a candidate neutrino object.

All of the 'Getter' functions listed here also have corresponding 'Setter' functions. To access the "Setter" function, simply append "Set" to the beginning of any of the functions (aside from `GetParticle` and `AddParticle`).

```c++
void AddParticle (ParticleContainer);
ParticleContainer GetParticle (int) const;

int RunNumber     () const;
int SubRunNumber  () const;
int EventNumber   () const;
int Index         () const;

int NumPFParticles  () const;
int NumPFPNeutrinos () const;
int Mode            () const;
std::string Origin  () const;
int CCNC            () const;

int PFParticlePdgCode () const;
int MCParticlePdgCode () const;


double mcVtxX  () const;
double mcVtxY  () const;
double mcVtxZ  () const;
double pfpVtxX () const;
double pfpVtxY () const;
double pfpVtxZ () const;

double Completeness () const;
double Purity       () const;

int NumMCHits   () const;
int NumMCHitsU  () const;
int NumMCHitsV  () const;
int NumMCHitsW  () const;
int NumPFPHits  () const;
int NumPFPHitsU () const;
int NumPFPHitsV () const;
int NumPFPHitsW () const;

int NumMatchedHits  () const;
int NumMatchedHitsU () const;
int NumMatchedHitsV () const;
int NumMatchedHitsW () const;


```