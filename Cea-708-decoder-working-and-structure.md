The file hosting the CEA - 708 decoder is [here](https://github.com/CCExtractor/ccextractor/blob/master/src/lib_ccx/ccx_decoders_708.c)

It contains all related unctions to implement the command parsed from packet called dtvcc(), and is coded in simple to complex approach, i.e. it starts with simpler functions from top, using them to develop further complex functions , finally adding them up to receive data-stream from function from other file and return required result.

Following diagram takes a hierarchal approach explaining components of decoder,

    