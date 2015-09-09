The goal of this process is to generate unique IDs for a resource based on identifying data components. These IDs can be used within databases, Web URIs, code to compute or process resource links, etc.

This process is technically a one-way reductive hash which means that there is a chance for collision. It maps the (infinite) total space of identifying data components to the hash result (just called the "hash" for simplicity). The hash result is defined within a 64-bit space, or some 18 quintillion values. This is a reasonable compromise between hash length and collision risk, as long as the algorithm is sufficiently distributive across the result space.

## Input: identifying data components

The identifying components are passed to the hash algorithm as an ordered mapping in key-value pairs. So for example, the following is an example Versa literate (Markdown) representation of a book using the schema.org <!-- [bibfra.me](http://bibfra.me) --> vocabulary.

    # jon-postel [Person]

    * name: Jonathan Bruce Postel
    * birthDate: 1943-08-06
    * gender: male
    * description: Jonathan Bruce Postel was an American computer scientist who made many significant contributions to the development of the Internet, particularly with respect to standards.

The input space has its own ID defined "jon-postel" but presumably you would not want this to affect the hash. The first step is to decide which of the properties to include as identifying data components for the hash. One might decide to include `name` and `birthDate`, or one might decide to also include `gender`. This is a decision which will change the has result, so it should be made carefully for each class of resource.

In the above case the resulting ordered hash instance can be represented as follows in JSON. Notice the expansion of the property URLs.

    [
        ["http://schema.org/name": "Jonathan Bruce Postel"],
        ["http://schema.org/birthDate": "1943-08-06"]
    ]

The situation is complicated by the fact that different databases might have different data about an entity which could be considered identifying. For example if another database also recorded a `deathDate`.

    # jon-postel [Person]

    * name: Jonathan Bruce Postel
    * birthDate: 1943-08-06
    * deathDate: 1998-10-16
    * gender: male
    * description: Jonathan Bruce Postel was an American computer scientist who made many significant contributions to the development of the Internet, particularly with respect to standards.

It would be reasonable to have that included in the identifying information as well, resulting in the following input to the hash generation.

    [
        ["http://schema.org/name": "Jonathan Bruce Postel"],
        ["http://schema.org/birthDate": "1943-08-06"],
        ["http://schema.org/deathDate": "1998-10-16"]
    ]

This would result in a different hash from the first case.

## Generating the bitwise ID

Execute the following steps to generate the bitwise, numerical value of the hash

* Serialize the input as an ordered mapping (see previous section) as a JSON string with no extraneous whitespace.
* Generate 64 bits from this string by taking the least significant 64 bits from a 128-bit MurmurHash3, yielding the resulting bitwise ID

### Notes

Example JSON serialization:

    [["http://schema.org/name":"Jonathan Bruce Postel"],["http://schema.org/birthDate":"1943-08-06"],["http://schema.org/deathDate":"1998-10-16"]]

Above has an MD5 checksum of 05e9b80e0e0f850974aae3ac76b08067

[MurmurHash](https://en.wikipedia.org/wiki/MurmurHash) "is a non-cryptographic hash function suitable for general hash-based lookup. It was created by Austin Appleby in 2008, and exists in a number of variants, all of which have been released into the public domain."

### Example

The sample input

    [["http://schema.org/name":"Jonathan Bruce Postel"],["http://schema.org/birthDate":"1943-08-06"],["http://schema.org/deathDate":"1998-10-16"]]

Generates 64 least significant bits as 7b8cb86f7a4d3c10 in hex form. The bits 30fdc5e7af4974fd are discarded from the MurmurHash3 result.

## Generating the character string hash


