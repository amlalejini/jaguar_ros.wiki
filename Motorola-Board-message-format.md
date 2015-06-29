# Message Format #
    msg[0] = Standard header           : STX0(0x5e)
    msg[1] = Standard header           : STX1(0x02)
    msg[2] = Comm type                 : COM_TYPE_PC/COM_TYPE_MOT(0x00,0x01)
    msg[3] = Unknown                   : Always zero (0)
    msg[4] = Message Type              : MOTORPOSITIONCTRL,SERVOCTRL, etc. (See CommConst.hpp)
    msg[5] = Data length               : Number of data bytes
    msg[6--6+Data_length] = Data Bytes : Data stored in big endian for multibyte data.
    msg[-3] = CRC Value                : Uses custom CRC method in MotionSensorDriver.cpp
    msg[-2] = Standard tail            : ETX0(0x5e)
    msg[-1] = Standard tail            : ETX1(0x0D)

# Message Types #
    COMTYPE_SYSTEM : 0xFF
    COMTYPE_SENSOR : 0x7F
    COMTYPE_MOTOR           : 40
    COMTYPE_MOTOR_SENSOR    : 0x7B
    COMTYPE_CUSTOM_SENSOR   : 0x7C
    COMTYPE_STANDARD_SENSOR : 0x7D
    MOTORPOSITIONCTRL       : 3
    MOTORPOSITIONCTRLALL    : 4
    MOTORPWMCTRL            : 5
    MOTORPWMCTRL            : 6
    MOTORVELOCITYCTRL       : 26
    MOTORVELOCITYCTRLALL    : 27
    MOTORPARAMETERSETTING   : 7
    SERVOCTRL               : 28
    SERVOCTRLALL            : 29
    MOTORENABLE             : 0x1E
    MOTORFRICCOMP           : 31
    CUSTOMIO                : 22
