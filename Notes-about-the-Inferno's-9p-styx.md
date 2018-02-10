# Notes about the Inferno's 9p/styx drivers

## devRead

data should be written to `*va`. to `va[count]` should be written *count* bytes. 

to write *n < count* bytes, va[n] --- va[count-1] should be feeled by zeros. 

to return **count**.

## devWrite

every time this entry is called, data to write is sent in `va[count]`. from va[**0**] to va[count-1]. not from va[offset]!

to return **count** of data (*va) was sent.


