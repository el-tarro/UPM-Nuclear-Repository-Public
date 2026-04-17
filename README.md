☢️☢️ UPM-Nuclear-Repository ☢️☢️

This public repository is the common space to store, document, and review scripts developed within the framework of UPM projects related to nuclear engineering and thermal-hydraulics.

Its objective is to ensure the reproducibility, traceability, and technical quality of the shared code, and promote open-source practices.

Repository Rules
1. Repository Structure
Each script or functional set of scripts must be stored in its own dedicated folder.
These folders should be placed within the directory corresponding to the code, tool, or project they belong to.
Loose code in the root directory of the repository will not be allowed.
2. Minimum Required Documentation
Each folder must include a README.md file.
The README must contain, at minimum:
A concise description of the script’s purpose.
Programming language and main dependencies.
Basic usage instructions.
Parameters or options that the user can modify.
Scripts without minimum documentation will not be accepted into the repository.
3. Pull Request Requirements
To open a Pull Request (PR), the author must have reached at least Level 1 of the Thermal-Hydraulics Workout.
Otherwise, the PR must be submitted in collaboration with a sufficiently qualified member (Senior).
4. Change Review
Reviewers assigned to a PR must have at least Level 3 of the Thermal-Hydraulics Workout.
The reviewer is responsible for validating:
The technical consistency of the code.
Compliance with the repository structure and documentation.
The clarity and maintainability of the script.
5. Naming Conventions
5.1 Folder Naming
Folder names must:
Use lowercase.
Avoid spaces (use _ if necessary).
Be descriptive and concise.
Recommended format:
project_type_brief_description
Examples:
trace_lb_loca_burst_calculation
relap5_comparison_against_quench21
5.2 Script Naming
Scripts must be named to clearly indicate their function.
General rules:
Lowercase.
No spaces.
Use _ as a separator.
Recommended format:
action_object_context.ext
Examples:
run_trace_case.py
parse_output_relap.m
plot_pressure_history.py
