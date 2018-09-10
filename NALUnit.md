TODO: add description

## nal_unit function

```js
nal_unit(NumBytesInNALunit) {
    forbidden_zero_bit                              f(1)
    nal_ref_idc                                     u(2)
    nal_unit_type                                   u(5)
    NumBytesInRBSP = 0
    nalUnitHeaderBytes = 1
    if (nal_unit_type == 14 || nal_unit_type == 20 ) {
        svc_extension_flag                          u(1)
        if (svc_extension_flag) {
            nal_unit_header_svc_extension()
        } else {
            nal_unit_header_mvc_extension()
        }
        nalUnitHeaderBytes += 3
    }
    for (i = nalUnitHeaderBytes; i < NumBytesInNALunit; i++) {
        if (i + 2 < NumBytesInNALunit && next_bits( 24 ) = = 0x000003) {
            rbsp_byte[ NumBytesInRBSP++ ]           b(8)
            rbsp_byte[ NumBytesInRBSP++ ]           b(8)
            i += 2
            emulation_prevention_three_byte         f(8) = 0x03
        } else {
            rbsp_byte[ NumBytesInRBSP++ ]           b(8)
        }
    }
}
```

