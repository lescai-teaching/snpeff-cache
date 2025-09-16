# Fix temporary snpEff database error

Utilizzare questo codice per risolvere l'errore di download del database di snpEff

Use this code to solve the temporary error of snpEff in downloading the database


## Download snpEff cache

make sure you know where you are located in terminal (with pwd)

assicurati (con pwd) di sapere in che cartella ti trovi


```
git clone https://github.com/lescai-teaching/snpeff-cache.git
```


## Annotate using the downloaded cache

make sure the location of the database /config/workspace/datiesame/anaysis matches your actual path (result of pwd): the path indicated below after `dataDir` is **just an example**, you must use the path where you actually cloned the repository on your machine!

assicurati che il path indicato "/config/workspace/datiesame/anaysis" corrisponda a dove ti trovi (con pwd): il percorso indicato dopo `dataDir` è **soltanto un esempio**, è necessario utilizzare il percorso dove effettivamente hai clonato il repository sulla macchina virtuale!

```
snpEff -Xmx4g ann -dataDir /config/workspace/datiesame/analysis/snpeff-cache -v hg38 results_ann.vcf >results_annotated.vcf
```


