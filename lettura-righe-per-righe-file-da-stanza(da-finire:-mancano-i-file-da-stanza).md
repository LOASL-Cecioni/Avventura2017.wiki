#include<stdlib.h>
#include<stdio.h>
main()
{
	FILE*fd;
	char buf[un numero];
	char*res;
	
	fd=fopen("righe.txt", "r");
	perror("Errore in apertura del file");
	exit(1);
}
while(1)
{
	res=fgets(buf,un numero,fd);
	if(res==NULL){
	break;
	printf("%s",buf);
}
fclose(fd);
return 0;
}