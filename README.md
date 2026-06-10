# jykl
#mvt
#include <stdio.h>
int main() {    int ms, n, i;    int p[20];    int used = 0;
    printf("Enter total memory available: ");    scanf("%d", &ms);
    printf("Enter number of processes: ");    scanf("%d", &n);
    for(i = 0; i < n; i++) {        printf("Enter memory required for P%d: ", i+1);        scanf("%d", &p[i]);    }
    printf("\nProcess\tMemory\tAllocated\n");
    for(i = 0; i < n; i++) {        if(used + p[i] <= ms) {            printf("%d\t%d\t1\n", i+1, p[i]);            used += p[i];        } else {            printf("%d\t%d\t0\n", i+1, p[i]);        }    }
    printf("\nTotal memory used = %d\n", used);    printf("External fragmentation = %d\n", ms - used);
    return 0;}
#mft
#include <stdio.h>
int main() {    int ms, bs, n, i;    int p[20];    int blocks, allocated = 0;    int internal = 0;
    // Input    printf("Enter total memory available in bytes: ");    scanf("%d", &ms);
    printf("Enter block size in bytes: ");    scanf("%d", &bs);
    printf("Enter the number of processes: ");    scanf("%d", &n);
    for(i = 0; i < n; i++) {        printf("Enter memory required for P%d: ", i+1);        scanf("%d", &p[i]);    }
    // Number of blocks    blocks = ms / bs;    printf("\nNumber of blocks available in memory: %d\n", blocks);
    printf("\nProcess\tMemory\tAllocated\tInternal Frag\n");
    for(i = 0; i < n; i++) {        if(allocated < blocks && p[i] <= bs) {            printf("%d\t%d\t1\t\t%d\n", i+1, p[i], bs - p[i]);            internal += (bs - p[i]);            allocated++;        } else {            printf("%d\t%d\t0\t\t0\n", i+1, p[i]);        }    }
    int external = ms - (blocks * bs);
    printf("\nTotal internal fragmentation = %d\n", internal);    printf("Total external fragmentation = %d\n", external);
    return 0;}
    #paging
    #include <stdio.h>

int main() {
    int page_table[10], n;
    int page, offset, frame_size;

    // number of pages
    printf("Enter number of pages: ");
    scanf("%d", &n);

    // page table (frame numbers)
    printf("Enter frame number for each page:\n");
    for(int i = 0; i < n; i++) {
        printf("Page %d: ", i);
        scanf("%d", &page_table[i]);
    }

    // frame size
    printf("Enter frame size: ");
    scanf("%d", &frame_size);

    // logical address
    printf("Enter page number and offset: ");
    scanf("%d %d", &page, &offset);

    // check validity
    if(page >= n || offset >= frame_size) {
        printf("Invalid Address\n");
    } else {
        int physical_address = page_table[page] * frame_size + offset;
        printf("Physical Address = %d\n", physical_address);
    }

    return 0;
}
#segmentation
#include <stdio.h>

int main() {
    int base[10], limit[10];
    int n, i, seg, offset;

    // number of segments
    printf("Enter number of segments: ");
    scanf("%d", &n);

    // input base & limit
    for(i = 0; i < n; i++) {
        printf("Base and Limit for segment %d: ", i);
        scanf("%d %d", &base[i], &limit[i]);
    }

    // logical address
    printf("Enter segment number and offset: ");
    scanf("%d %d", &seg, &offset);

    // check valid or not
    if(seg >= n || offset >= limit[seg]) {
        printf("Invalid Address\n");
    } else {
        printf("Physical Address = %d\n", base[seg] + offset);
    }

    return 0;
}
#Fifo
#include <stdio.h>
int main() {    int p[50], f[10], n, m, i, j, k = 0, faults = 0, found;
    scanf("%d", &n);    for(i = 0; i < n; i++) scanf("%d", &p[i]);
    scanf("%d", &m);    for(i = 0; i < m; i++) f[i] = -1;
    for(i = 0; i < n; i++) {        found = 0;
        for(j = 0; j < m; j++)            if(f[j] == p[i]) found = 1;
        if(!found) {            f[k] = p[i]; // replace oldest            k = (k + 1) % m; // move pointer            faults++;        }    }
    printf("Page Faults = %d", faults);    return 0;}
  #lru
  #include <stdio.h>
int main() {    int p[50], f[10], n, m, i, j, k, pos, faults = 0;
    scanf("%d", &n);    for(i = 0; i < n; i++) scanf("%d", &p[i]);
    scanf("%d", &m);    for(i = 0; i < m; i++) f[i] = -1;
    for(i = 0; i < n; i++) {        int found = 0;
        for(j = 0; j < m; j++)            if(f[j] == p[i]) found = 1;
        if(!found) {            int lru = i, index = 0;
            for(j = 0; j < m; j++) {                int k;                for(k = i - 1; k >= 0; k--)                    if(f[j] == p[k]) break;
                if(k < lru) {                    lru = k;                    index = j;                }            }
            f[index] = p[i];            faults++;        }    }
    printf("Page Faults = %d", faults);    return 0;}
    
