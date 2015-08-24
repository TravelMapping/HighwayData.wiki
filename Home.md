Welcome to the HighwayData wiki!

This repository contains the TravelMapping project's highway data.

See also: [[Fork-&-Pull-Instructions-for-Highway-Data-Updating]]

# Data Organization

* The hwy_data directory and its subdirectories contain the current highway data.

## Archival Data

Some data in this repository is here for historical purposes, and is not used by the project in its current form.

* The chm_final directory and its subdirectories contain the last "data" folder from the original CHM project.

## Special Files

* The systems.csv file lists the highway systems, both active and in-development (as indicated by the last field) that are part of the project.  Anything not listed here will not be processed during site updates.

* The updates.csv file lists the highway data updates that end-users need to be aware of.  This information is stored in the database and is available through a (to-be-improved) web interface.

* The datacheckfps.csv file has the list of false positive datacheck errors that can safely be ignored because they are known not to be problematic.  Every datacheck error in active systems should have an entry in this file (or be fixed if it is not a false positive, of course), and any in-development system should address all datacheck errors by fixing the error or adding an entry to this file before activation.

# Collaborator Notes

## Folder Format
Files sorted by region or subregion and then by system
File path is

      <(sub)region code>/<system>/<(sub)region code>.<route>.wpt

## Who manages which region
Bold regions are free, italics being who used to maintain them
###USA
* AK Alaska - Oscar 
* AL Alabama - Adam 
* AR Arkansas - Eric 
* **AZ** Arizona - _Si_ 
* CA California - Oscar 
* CO Colorado - Si 
* CT Connecticut - Eric (yakra)
* **DC** District of Columbia - _Tim_
* **DE** Delaware - _Tim (admin)_ 
* FL Florida - James (rickmastfan67) 
* GA Georgia - James (rickmastfan67) 
* HI Hawaii - Oscar 
* IA Iowa - Jeff (jeffm) 
* **ID** Idaho - _Si_ 
* IL Illinois - Jeff 
* IN Indiana - _Tim (admin)_ Si
* KS Kansas - Eric (yakra) 
* **KY** Kentucky - _Tim_
* **LA** Lousiana - _Tim (temp)_
* MA Massachusetts - Jim 
* **MD** Maryland - _Tim (admin)_ 
* ME Maine - Eric (yakra) 
* MI Michigan - Dave (dfilpus) 
* MN Minnesota - Adam 
* MO Missouri - Jeff (jeffm) 
* MS Mississippi - Adam 
* MT Montana - Si 
* NC North Carolina - Dave (dfilpus) 
* ND North Dakota - Eric 
* NE Nebraska - Eric (yakra) 
* NH New Hampshire - Eric (yakra) 
* **NJ** New Jersey - _Tim (admin)_
* NM New Mexico - Jim 
* **NV** Nevada - _Si_
* NY New York - Jim 
* OH Ohio - Dave (dfilpus) 
* OK Oklahoma - Eric 
* **OR** Oregon - _Si_ Bickendan
* **PA** Pennsylvania - _Tim (admin)_
* PR Puerto Rico - Si
* RI Rhode Island - Eric (yakra) 
* SC South Carolina - James (rickmastfan67) 
* SD South Dakota - Jeff (jeffm) 
* TN Tennessee - James (rickmastfan67) 
* TX Texas - Eric 
* **UT** - _Si_ Nick?
* VA Virginia - Dave
* VI Virgin Islands - Si
* VT Vermont - Eric (yakra) Adam (froggie) 
* WA Washington - Dave 
* WI Wisconsin - Jeff (jeffm) 
* WV West Virginia - James
* WY Wyoming - Si

###Canada
* AB Alberta - Eric 
* BC British Colombia - Oscar 
* MB Manitoba - Eric 
* NB New Brunswick - Eric (yakra) 
* NL Newfoundland and Labrador - Eric
* NS Nova Scotia - Eric 
* NT Northwest Territories - Oscar 
* NU Nunavut - not needed, no highways
* ON Ontario - James (rickmastfan67) 
* PE Prince Edward Island - Eric 
* QC Quebec - _Tim_ Oscar
* SK Saskatchewan - Oscar 
* YK Yukon - Oscar 

###Elsewhere
* ALB Albania - ''Tim'' Si
* AND Andorra - Si
* ARM Armenia - ''Tim'' Si
* AUT Austria - ''Tim'' Si
* AZE Azerbaijan - ''Tim'' Si
* BEL Belgium - Si 
* BGR Bulgaria - Si 
* BIH Bosnia and Herzegovina - ''Tim'' Si
* BLR Belarus - Si 
* CHE Switzerland - Si
* CHN China
 * HGK Hong Kong - Si
* **CUB** Cuba - _Tim (started but didn't make files)_
* CYP Cyprus - _Tim_ Si
* CZE Czechia - _Tim_ Si
* DEU Germany - _Tim_ Si
* DNK Denmark - _Tim_ Si
* ESP Spain - _Tim_ Si
* EST Estonia - Si 
* FIN Finland - Si 
* FRA France
 * FRA France - Si
 * GLP Guadaloupe - Si
 * GUY Guyana - Si
 * MAF Saint Martin - Si
 * MTQ Martinique - Si
 * REU Reunion - Si
 * SPM St Pierre Miquelon - Si
* GBR United Kingdom
 * CYM Cayman Islands - Si
 * ENG England - Si
 * NIR Northern Ireland - Si
 * SCT Scotland - Si
 * WLS Wales - Si
* GEO Georgia - _Tim_ Si
* GRC Greece - _Tim_ Si
* HUN Hungary - _Tim_ Si
* HRV Croatia - _Tim_ Si
* IMN Isle of Man - Si
* IRL Ireland - Si
* ITA Italy - _Tim_ Si
* JAM Jamaica - _Tim_ Si
* JEY Jersey - Si
* KAZ Kazakhkstan - _Tim_ Si
* KGZ Kyrgyzstan - _Tim_ Si
* LTU Lithuania - Si 
* LUX Luxembourg - Si 
* LVA Latvia - Si 
* MDA Moldova - Si
* **MEX** Mexico - _Si_
* MKD Macedonia - _Tim_ Si
* MNE Montenegro - _Tim_ Si
* MOR Morocco - Si
* MYS Malaysia - Si
* NLD Netherlands
 * ABW Aruba - Si
 * NLD Netherlands - Si 
* NOR Norway
 * NOR Norway - Si 
* POL Poland - _Tim_ Si
* PRT Portugal - _Tim_ Si
* RKS Kosovo - _Tim_ Si
* ROU Romania - Si 
* RUS Russia - _Tim_ Si
* SGP Singapore - Si
* SRB Serbia - _Tim_ Si
* SVK Slovakia - _Tim_ Si
* SVN Slovenia - _Tim_ Si
* SWE Sweden - _Tim_ Si
* TJK Tajikistan - _Tim_ Si
* TKM Turkmenistan - _Tim_ Si
* TUR Turkey - _Tim_ Si
* UKR Ukraine
 * CRM Crimea - Si
 * UKR Ukraine - Si 
* UZB Uzbekistan - _Tim_ Si