# ip-allowlist-automation
A Python script that automates the management of IP allow lists by removing unauthorized IP addresses from a file. Built for use in cybersecurity environments to streamline access control and enhance system security.

## Open the file that contains the allow list
import_file = "allow_list.txt"
with open(import_file, "r") as file:


Explanation:

open() is used to open the file in read mode ("r").

with ensures the file is properly closed after it’s accessed.

file is the variable that represents the opened file.

## Read the file contents
    ip_addresses = file.read()


Explanation:

.read() reads the entire contents of the file as a single string.

This is stored in the ip_addresses variable for further processing.

## Convert the string into a list
ip_addresses = ip_addresses.split("\n")


Explanation:

.split("\n") breaks the string into a list of IPs by splitting at line breaks.

Each line (IP address) becomes an element in the list.

## Iterate through the remove list
remove_list = ["192.168.1.10", "10.0.0.3"]
for element in remove_list:


Explanation:

for loop iterates over each item (element) in remove_list.

This is a basic iteration structure in Python.

## Remove IP addresses that are on the remove list
    if element in ip_addresses:
        ip_addresses.remove(element)


Explanation:

The if condition checks if the current element exists in ip_addresses.

If it does, .remove() deletes it from the list.

This works without issue because we assume no duplicates in the ip_addresses list.

## Update the file with the revised list of IP addresses
ip_addresses = "\n".join(ip_addresses)
with open(import_file, "w") as file:
    file.write(ip_addresses)


Explanation:

.join() turns the list back into a string, with each IP on a new line.

The file is opened again, this time in write mode ("w"), which overwrites it.

.write() saves the updated content to the file.
