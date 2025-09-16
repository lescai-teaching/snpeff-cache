# Fix temporary snpEff database error

Utilizzare questo codice per risolvere l'errore di download del database di snpEff

Use this code to solve the temporary error of snpEff in downloading the database


make sure you know where you are located in terminal (with pwd)

assicurati (con pwd) di sapere in che cartella ti trovi


```
git clone https://github.com/lescai-teaching/snpeff-cache.git
```

make sure the location of the database /config/workspace/datiesame/anaysis matches your actual path (result of pwd)

assicurati che il path indicato "/config/workspace/datiesame/anaysis" corrisponda a dove ti trovi (con pwd)

```
snpEff -Xmx4g ann -dataDir /config/workspace/datiesame/anaysis/snpeff-cache -v hg38 results_ann.vcf >results_annotated.vcf
```


