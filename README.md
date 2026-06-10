```verilog
module ALU(
input [3:0] A,
input [3:0] B,
input [1:0] Sel,
output reg [3:0] Result
);

always @(*)
begin
case(Sel)
2'b00: Result = A + B;
2'b01: Result = A - B;
2'b10: Result = A & B;
2'b11: Result = A | B;
default: Result = 4'b0000;
endcase
end
endmodule

