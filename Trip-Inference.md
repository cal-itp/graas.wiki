Trip Inference is a means to determine what trip a vehicle is on based on various data sources, such as time of day, GPS location and block assignments. Performance for Trip Inference is measured by running against a set of archived real-world trips, and then calculating the percentage of how trip IDs inferred by the system were actually correct. A score of 0% means no inferred IDs were correct, while 100% signifies that all of the inferred IDs were correct.

After initial implementation of the system, we measured a baseline of 59%.

<img width="862" alt="ti-02-02" src="https://user-images.githubusercontent.com/833549/172705733-b783341e-8661-4402-8dec-63d2e55d33cd.png"><p><p><p>

A series of performance optimizations took us to 85%.

<img width="856" alt="ti-02-16" src="https://user-images.githubusercontent.com/833549/172705880-dad7df48-e2e5-4cbf-adfe-7c330176fc1a.png"><p><p><p>

And finally, including block assignment data in the inference process gave us a score of 97% for the archived trips.

 
<img width="872" alt="ti-06-08-bulk" src="https://user-images.githubusercontent.com/833549/172706156-fdc9b078-4b82-44fb-9589-ba7e46e663b9.png">

