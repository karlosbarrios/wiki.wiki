#---para ver en que controlador de dominio esta:
nltest /DSGETDC:

#---para forzar que se conecte a otro controlador de dominio:
nltest /SC_RESET:UANALISIS.GOB.GT\DACDOMCTL1