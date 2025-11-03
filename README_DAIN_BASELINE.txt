Organization of R notebook files:
1) to join all data: Use "Updated_DAIN_metadata_creation_Rnotebook.Rmd" 
("C:\Users\Lymarie M Diaz\UMass Medical School Dropbox\Lymarie Diaz-Diaz\DAIN_Baseline_Analysis\R_Stats\Updated_DAIN_metadata_creation_Rnotebook.Rmd")

2) to join microbiome data use "1_principal_DAIN_stool.R" 
("C:\Users\Lymarie M Diaz\UMass Medical School Dropbox\Lymarie Diaz-Diaz\DAIN_Baseline_Analysis\R_Stats\0.Metagenomics\R_WGS\1_principal_DAIN_stool.R")

3)For analysis  use "DAIN_Baseline_Analyisis_code.Rmd"
This contains data from the first 60patients that fully complied to BSL 
("PR_1001" "PR_1002" "PR_1003" "PR_1004" "PR_1005" "PR_1006" "PR_1007" "PR_1008" "PR_1009" "PR_1010" "PR_1011"
"PR_1012" "PR_1013" "PR_1014" "PR_1015" "PR_1016" "PR_1018" "PR_1019" "PR_1020" "PR_1021" "PR_1023" "PR_1024"
"PR_1025" "PR_1026" "PR_1028" "PR_1029" "PR_1030" "PR_1031" "PR_1032" "PR_1033" "PR_1034" "PR_1035" "PR_1036"
"PR_1037" "PR_1038" "PR_1040" "PR_1041" "PR_1042" "PR_1044" "PR_1045" "PR_1046" "PR_1047" "PR_1048" "PR_1049"
"PR_1050" "PR_1051" "PR_1052" "PR_1053" "PR_1054" "PR_1055" "PR_1056" "PR_1057" "PR_1058" "PR_1059" "PR_1060"
"PR_1061" "PR_1062" "PR_1063" "PR_1064" "PR_1065")
Files necessary to run the code:
1) met/met_div_rel_sp_gtdb_DAIN.csv <esta contiene todo
2) met/20250826_met_BSL.csv
3) food_patterns/pattern_food_HEI_merged.csv
4) Medication_database.csv ->curated  with medical records by clinical coordinators
5) met/20251008_met_BSL_withmeds.csv <-metadata with meds and factors
6) gtdb_merged_rel_ab_table.txt ->to create phyloseq object
7) phy_mtph_gtdb2.rds <- phyloseq object
8) 2.Cytokines/DAIN_clean_data_cytokines.csv<-cytokines metadata 