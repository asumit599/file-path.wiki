Welcome to the file-path wiki!
import os

# Define the directory where the subject files are located
input_directory = 'path/to/subject_files'  # Replace with the actual path to the input files
output_directory = 'path/to/output_results'  # Replace with the path where output files will be saved

# Ensure the output directory exists
os.makedirs(output_directory, exist_ok=True)

# Function to read subject files and calculate averages
def calculate_averages(file_path):
    try:
        with open(file_path, 'r') as file:
            lines = file.readlines()
            if not lines:
                return None  # Skip empty files

            scores = []
            for line_number, line in enumerate(lines, start=1):
                # Skip headers if needed (assume first line is a header)
                if line_number == 1 and 'SubjectCode' in line:
                    continue

                data = line.strip().split(',')
                if len(data) != 5:
                    print(f"Skipping malformed line {line_number} in {file_path}: {line.strip()}")
                    continue  # Skip malformed lines

                # Extract and validate scores
                try:
                    assignment1 = float(data[1])
                    assignment2 = float(data[2])
                    midterm = float(data[3])
                    final_exam = float(data[4])
                    scores.append((assignment1, assignment2, midterm, final_exam))
                except ValueError:
                    print(f"Skipping non-numeric data on line {line_number} in {file_path}: {line.strip()}")
                    continue  # Skip lines with non-numeric data

            if not scores:
                print(f"No valid scores found in {file_path}")
                return None  # Return None if no valid scores are found

            # Calculate averages
            total_scores = [sum(x) for x in zip(*scores)]
            num_records = len(scores)
            averages = [total / num_records for total in total_scores]
            return averages
    except Exception as e:
        print(f"Error processing file {file_path}: {e}")
        return None

# Process each file in the directory
subject_files = [f for f in os.listdir(input_directory) if os.path.isfile(os.path.join(input_directory, f))]

for subject_file in subject_files:
    subject_path = os.path.join(input_directory, subject_file)
    subject_code = os.path.splitext(subject_file)[0]  # Assuming the file name is the subject code
    averages = calculate_averages(subject_path)

    if averages:
        # Save the results to a new text file
        output_file_path = os.path.join(output_directory, f"{subject_code}_avg.txt")
        with open(output_file_path, 'w') as output_file:
            output_file.write(f"Averages for {subject_code}:\n")
            output_file.write(f"Assignment 1: {averages[0]:.2f}\n")
            output_file.write(f"Assignment 2: {averages[1]:.2f}\n")
            output_file.write(f"Midterm Exam: {averages[2]:.2f}\n")
            output_file.write(f"Final Exam: {averages[3]:.2f}\n")

print("Processing complete. Results are saved in the output directory.")
