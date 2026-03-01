#  File Operations & Text Processing

## Viewing Files

```
head file.txt
tail file.txt
tail -f logfile.log
less file.txt
more file.txt
zcat file.gz
```

## Text Processing

```
wc file.txt
sort file.txt
cut -b 1-5 file.txt
diff file1 file2
```

## Output Handling

```
echo "Hello" | tee output.txt
```

## Links

### Hard Link

```
ln source target
```

### Soft Link

```
ln -s source target
```

