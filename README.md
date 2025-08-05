1°- CLONAMOS EL REPO
git clone ///
User: LucaLorenzonUTN
Password: ///

2°- CAMBIAMOS LAS IPS
./configure.sh ip_memory 192.168.1.
./configure.sh ip_kernel 192.168.1.
./configure.sh ip_cpu 192.168.1.
./configure.sh ip_io 192.168.1.

3°- EJECUTAMOS LAS PRUEBAS
----------------------------------------------------------------------------------
* Prueba de Corto plazo:

1) FIFO: go run memoria/memoria.go memoria_cortoplazo
	 go run kernel/kernel.go kernel_fifo_cortoplazo PLANI_CORTO_PLAZO 0
	 go run cpu/cpu.go cpu1_cortoplazo 1
	 go run cpu/cpu.go cpu2_cortoplazo 2
	 go run io/io.go config_io1 DISCO
	 go run io/io.go config_io2 DISCO

2) SJF: go run memoria/memoria.go memoria_cortoplazo
	go run kernel/kernel.go kernel_sjf_cortoplazo PLANI_CORTO_PLAZO 0
	go run cpu/cpu.go cpu1_cortoplazo 1
	go run io/io.go config_io1 DISCO

3) SRT: go run memoria/memoria.go memoria_cortoplazo
	go run kernel/kernel.go kernel_srt_cortoplazo PLANI_CORTO_PLAZO 0
	go run cpu/cpu.go cpu1_cortoplazo 1
	go run io/io.go config_io1 DISCO
----------------------------------------------------------------------------------
* Prueba de Largo y Mediano plazo:

1) FIFO: go run memoria/memoria.go memoria_lym
	 go run kernel/kernel.go kernel_fifo_lym PLANI_LYM_PLAZO 0
	 go run cpu/cpu.go cpu_lym 1
	 go run io/io.go config_io1 DISCO

2) PMCP: go run memoria/memoria.go memoria_lym
	 go run kernel/kernel.go kernel_pmcp_lym PLANI_LYM_PLAZO 0
	 go run cpu/cpu.go cpu_lym 1
	 go run io/io.go config_io1 DISCO
----------------------------------------------------------------------------------
* Prueba de SWAP:
	go run memoria/memoria.go memoria_swap
	go run kernel/kernel.go kernel_swap MEMORIA_IO 90
	go run cpu/cpu.go cpu_swap 1
	go run io/io.go config_io1 DISCO
----------------------------------------------------------------------------------
BORRAR EL SWAPFILE.BIN!!!!
hexdump -C 
----------------------------------------------------------------------------------
* Prueba de Caché:


1) CLOCK: go run memoria/memoria.go memoria_cache
	  go run kernel/kernel.go kernel_cache MEMORIA_BASE 256
	  go run cpu/cpu.go cpu_clock_cache 1
	  go run io/io.go config_io1 DISCO

2) CLOCKM: go run memoria/memoria.go memoria_cache
	   go run kernel/kernel.go kernel_cache MEMORIA_BASE 256
	   go run cpu/cpu.go cpu_clockm_cache 1
	   go run io/io.go config_io1 DISCO
----------------------------------------------------------------------------------
* Prueba de TLB:

1) FIFO: go run memoria/memoria.go memoria_tlb
	 go run kernel/kernel.go kernel_tlb MEMORIA_BASE_TLB 256
	 go run cpu/cpu.go cpu_fifo_tlb 1
	 go run io/io.go config_io1 DISCO

2) LRU: go run memoria/memoria.go memoria_tlb
	go run kernel/kernel.go kernel_tlb MEMORIA_BASE_TLB 256
	go run cpu/cpu.go cpu_lru_tlb 1
	go run io/io.go config_io1 DISCO
----------------------------------------------------------------------------------
BORRAR EL SWAPFILE.BIN Y LOS DUMPS!!!
----------------------------------------------------------------------------------
* Prueba de Estabilidad General:
	go run memoria/memoria.go memoria_estabilidad
	go run kernel/kernel.go kernel_estabilidad ESTABILIDAD_GENERAL 0
	go run cpu/cpu.go cpu1_estabilidad 1
	go run cpu/cpu.go cpu2_estabilidad 2
	go run cpu/cpu.go cpu3_estabilidad 3
	go run cpu/cpu.go cpu4_estabilidad 4
	go run io/io.go config_io1 DISCO
	go run io/io.go config_io2 DISCO
	go run io/io.go config_io3 DISCO
	go run io/io.go config_io4 DISCO
----------------------------------------------------------------------------------



