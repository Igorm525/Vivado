    AXI JTAG
    reset_hw_axi [get_hw_axis hw_axi_1]
    // чтение
    set address 0x4001_4008
    set sta5 sta5
    create_hw_axi_txn $sta5 [get_hw_axis hw_axi_1] -type read -address $address -len 1 -force
    run_hw_axi [get_hw_axi_txns $sta5]

    // запись
    reset_hw_axi [get_hw_axis hw_axi_1]
    set address 0x4002_4040
    set w6 w6
    create_hw_axi_txn $w6 [get_hw_axis hw_axi_1] -type write -address $address -len 1 -data {00000001} -force
    run_hw_axi [get_hw_axi_txns $w6]
