# Use Case 1
Verifies the impedances of the power rails before programming the UUT, then reads a tension.

The order of execution must be:
1. Verify the impedances
2. Program the UUT
3. Read the tension

The impedances can be executed out of order.

## sequence.lua
This file contains the description of the conditions that needs to be met by the board for a PASS status.
```lua
local Testbench = require "testbench.lua"

Describe("Test Sequence", function()
    Test("Impedances", function(params)
            local impedance = Testbench.GetImpedance(params.Point, params.Range)
            -- Allow 10% of deviation, injecting 1V.
            Expect(impedance).ToBeNear(params.Expected, 0.10, 1.0) 
        end,
        {
            -- Expects impedance VCC-GND to be ~1M.
            -- Expects impedance VCCB-GND to be ~100k.
            -- Expects impedance VBAT-GND to be ~10M.
            {Point = "VCC", Expected = 1.0*10^6, Range = "1M"},
            {Point = "VCCB", Expected = 1.0*10^5, Range = "100k"},
            {Point = "VBAT", Expected = 1.0*10^7, Range = "1M"}
        })

    Test("Program UUT", function()
        local result = Testbench.ProgramUUT()
        Expect(result).ToBeTrue()
    end).Requires("Impedances").ToPass()

    Test("Read Tension", function()
        local tension = Testbench.GetTension("TP1")
        -- Expects 1V +/- 1%.
        Expect(tension).ToBeNear(1.0, 0.01)
    end).Requires("Impedances").ToPass()
        .Requires("Program UUT")

    Test("Always Passes", function()
        local alwaysTrue = Testbench.AlwaysTrue()
        Expect(alwaysTrue).ToBeTrue()
    end)
end
)
```

## testbench.lua
This file contains the functions that are specific for the test bench, interfacing with the HAL. It also contains the mapping of abstract, project-specific signals to their real-life counterpart.

```lua
local testbench = {}

local Signals = require "signal.lua"

local Mapping = {
    VCC = {DaughterboardId = 0, SignalId = Signals.U1_A0},
    VCCB = {DaughterboardId = 0, SignalId = Signals.U1_A1},
    VBAT = {DaughterboardId = 0, SignalId = Signals.U1_A2}
}

local Ranges = {
    ["100"] = 0,
    ["5k"] = 1,
    ["100k"] = 2,
    ["1M"] = 3
}

function testbench.GetImpedance(point, range, injectedTension)
    local signal = Mapping[point]
    if signal == nil then error("Invalid point!") end
    local rangeId = Ranges[range]
    if rangeId == nil then error("Invalid range!") end

    -- First inject the tension on the test point.
    local order = HAL.NewOrder(HAL.Generator)
    order:SelectPoint(signal)  -- Select the injection point.
    order:SetFrequency(0)            -- DC signal.
    order:SetTension(1)              -- Signal's tension = 1V
    order:SetRange(rangeId)          -- Resistor range to use.

    -- Send the order to the generator.
    HAL.SendOrder(order)

    
end