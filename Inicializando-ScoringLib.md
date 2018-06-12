La carpeta Include puede ser utilizada tanto en Release o Debug, una vez incluida se deber incluir el Scores.h en tu main:

#include "Scores.h"

Dependiendo del tipo de build de proyecto se debe tener en cuenta la libreria a añadir.

Una vez configurado la adicion de las Librerias y el Include se debe escribir en el Main para inicializar ScoringLib:

Scores::Scores::Scores();

Teniendo en cuenta esto una vez que se termina el programa hay que ejecutar:

Scores::Scores::~Scores();
