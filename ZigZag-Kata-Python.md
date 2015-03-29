First Test
__author__ = 'Sony'


class ZigzagMatrix(object):
    @classmethod
    def sort(cls, param):
        return ["1,1"]

==============================================
Second Test
class ZigzagMatrix(object):
    @classmethod
    def sort(cls, param):
        startSubMatrix = "1,1"
        if(param==2):
            startSubMatrix+=";1,2;2,1;2,2"
        return [startSubMatrix]

=================================================
Third Test
class ZigzagMatrix(object):
    @classmethod
    def sort(cls, param):
        startSubMatrix = "1,1"
        if (param == 2):
            startSubMatrix += ";1,2;2,1;2,2"
        if param == 3:
            startSubMatrix += "1,1;1,2;2,1;3,1;2,2;1,3;2,3;3,2;3,3"
        return [startSubMatrix]

========================================================
Fourth Test
class ZigzagMatrix(object):
    @classmethod
    def sort(cls, param):
        startSubMatrix = "1,1"
        if param > 1:
            twoSubMatrix = ";1,2;2,1"
        if (param == 2):
            startSubMatrix += (twoSubMatrix + ";2,2")
        if param == 3:
            startSubMatrix += (twoSubMatrix + ";3,1;2,2;1,3;2,3;3,2;3,3")
        if param == 4:
            startSubMatrix += ";3,1;2,2;1,3;4,1;2,3;3,2;4,1;4,2,3,3;2,4;3,4;4,3;4,4";
        return [startSubMatrix]

===============================================================
Fifth
class ZigzagMatrix(object):
    @classmethod
    def sort(cls, param):
        startSubMatrix = "1,1"
        if param > 1:
            twoSubMatrix = ";1,2;2,1"
        if (param == 2):
            startSubMatrix += (twoSubMatrix + ";2,2")
        if param > 2:
            threeSubMatrix = twoSubMatrix + ";3,1;2,2;1,3"
        if param == 3:
            startSubMatrix += (threeSubMatrix + ";2,3;3,2;3,3")
        if param > 3:
            fourSubMatrix = threeSubMatrix + ";1,4;2,3;3,2;4,1"
        if param == 4:
            startSubMatrix += (fourSubMatrix + ";4,2;3,3;2,4;3,4;4,3;4,4")
        if param == 5:
            startSubMatrix += ";1,4;2,3;3,2;4,1 ;5,1;4,2;3,3;2,4;1,5;2,5;3,4;4,3;5,2;5,3;4,4;3,5;4,5;5,4;5,5"
        return [startSubMatrix]

================================================================
Refactor With no Test
__author__ = 'Sony'


class ZigzagMatrix(object):
    @classmethod
    def sort(cls, param):
        startSubMatrix = "1,1"
        if param > 1:
            # twoSubMatrix = ";1,2;2,1"
            twoSubMatrix = ""
            xIndex = 1
            yIndex = 2
            while xIndex <= 2:
                twoSubMatrix += ";" + (str(xIndex) + "," + str(yIndex))
                yIndex -= 1
                xIndex += 1

    if (param == 2):
        startSubMatrix += (twoSubMatrix + ";2,2")
    if param > 2:
        threeSubMatrix = twoSubMatrix + ";3,1;2,2;1,3"
    if param == 3:
        startSubMatrix += (threeSubMatrix + ";2,3;3,2;3,3")
    if param > 3:
        fourSubMatrix = threeSubMatrix + ";1,4;2,3;3,2;4,1"
    if param == 4:
        startSubMatrix += (fourSubMatrix + ";4,2;3,3;2,4;3,4;4,3;4,4")
    if param == 5:
        startSubMatrix += (fourSubMatrix + ";5,1;4,2;3,3;2,4;1,5;2,5;3,4;4,3;5,2;5,3;4,4;3,5;4,5;5,4;5,5")
    return [startSubMatrix]