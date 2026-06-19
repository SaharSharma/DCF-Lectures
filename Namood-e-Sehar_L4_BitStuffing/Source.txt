/*
Name: Namood - e - sehar
ID : 121979207
Lab 04 BIt Stuffing
*/
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>

#define afterStuffing 17
#define stuffing 15
#define flagSize 8

void red()
{
	printf("\033[1;31m");
}

void yellow()
{
  printf("\033[1;33m");
}

void blue()
{
	printf(" \033[0;34m");
}

int main()
{
	int  i, k;

	int data[stuffing] = { 0,1,1,1,1,1,1,0,1,1,1,1,1,1,0 };
	int datasent[afterStuffing];

	int flag[flagSize] = { 0,1,1,1,1,1,1,0 };

	int stuffingCount = 0;
	int charCount = 0;
	int occurrence = 0;
	int check = 5;
	
	yellow();
	printf("Before Stuffing: ");
	for (i = 0; i < stuffing; i++)
	{
		printf("%d ", data[i]);
	}
	printf(" -- %d characters\n", stuffing);
	printf("After Stuffing:  ");
	red();

	for (i = 0; i < stuffing; i++)
	{
		if (data[i] == 1) {

			if (occurrence == check) {

				datasent[stuffingCount] = 0;
				stuffingCount++;

				printf("0 ");
				charCount++;
				occurrence = 0;

			}

			datasent[stuffingCount] = data[i];
			stuffingCount++;

			printf("%d ", data[i]);
			charCount++;
			occurrence++;

		}
		else {

			datasent[stuffingCount] = data[i];
			stuffingCount++;

			printf("%d ", data[i]);
			charCount++;
			occurrence = 0;

		}
	}

	yellow();
	printf(" -- %d characters\n", charCount);

	printf("After Framming: ");
	blue();
	for (k = 0; k < flagSize; k++)
	{
		printf("%d ", flag[k]);
	}
	yellow();
	for (k = 0; k < stuffingCount; k++)
	{
		printf("%d ", datasent[k]);
	}
	blue();
	for (k = 0; k < flagSize; k++)
	{
		printf("%d ", flag[k]);
	}
	yellow();

}

	