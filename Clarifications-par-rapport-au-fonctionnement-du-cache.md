Lors du chargement d'un employé (par exemple), les compétences référencées sont automatiquement chargées en mémoire. Une fois les compétences en question sont chargées, elle sont affectés à l'employé et mis en cache. Le cache n'enregistre pas les objets qu'il gère par valeur, mais par référence (système clé(string:classe d'entité+ID) - valeur(référence) ). 

Avec ce choix, la modification d'une compétence est directement visible sur l'employé qui la possède.

**Par conséquent, chaque entité doit avoir une référence UNIQUE en mémoire (un seul objet).**

