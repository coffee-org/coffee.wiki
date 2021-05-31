

# 1. Download and install coffee

coffee is a set of plugins for milk. To download milk with coffee plugins :

	git clone https://github.com/milk-org/milk.git
	cd milk
	./fetch_coffee_dev.sh

Compilation uses cmake :

	mkdir _build
	cmake ..
	make
	sudo make install

To compile with Python wrappper :

	cmake .. -Dbuild_python_module=ON -DPYTHON_EXECUTABLE=python3


---

# 2. Dependancies

Dependancies are inherited from milk. Check milk dependancies for details.


