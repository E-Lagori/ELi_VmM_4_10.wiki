Welcome to the ELi_VmM_4_10 wiki!
Welcome to the Eli_VmM_4_00 wiki!

Provides documentation for  Eli_Vmp_4_00 which is an ELagori Gain Controlled Microphone capable of providing gain in the range from -40dB to 28dB.


Class Definition:

Name: VMp_4_00

The class defines the variables and methods for manipulating the gain of the Microphone.


Members:

1.	Vmp_4_00(int address = 22) 
The function is a constructor to assign the address of the ELagori Gain Controlled Microphone Board.
•	address – type: int – Assigns the address to the Gain Controlled Microphone Board provided by the user. If not provided, assign 22 as address.
2.	int SetGain(float gain_dB) The function is used for providing the required gain within the range.
•	gain_dB – type: float – Gain of the mic to be set.
3.	void StoreGain() The function is used for storing the present Gain value in the memory.
4.	void RestoreGain() The function is used for restoring the stored value from the memory.
5.	float IncrementGain(float inc_dB) The function is used to increment the gain by specified value.
•	inc_dB – type: float – Amount of increment required in the gain. 
6.	float DecrementGain(float dec_dB) The function is used to decrement the gain by specified value.
•	dec_dB – type: float – Amount of decrement required in the gain. 
7.	float Amplify(float amp_factor) The function is used to amplify the gain by specified value.
•	amp_factor – type: float – The amount of times gain needs to be amplified.
8.	float Attenuate(float att_factor) The function is used to attenuate the gain by specified value.
•	att_factor – type: float – The amount of times gain needs to be attenuated.
9.	float presentGain() This function returns the gain value which is set presently.

NOTE: If the given value exceeds the provided gain range, then gain will be saturated (set to maximum or minimum depending on the value given).
